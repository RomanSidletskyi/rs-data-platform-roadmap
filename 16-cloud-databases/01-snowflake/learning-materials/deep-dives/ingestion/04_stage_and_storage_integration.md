# Snowflake Stage: storage access, integrations, and production boundaries

**Audience:** from engineers creating their first stage to architects designing storage access across teams. **Prerequisite:** [publish and verify the Azure orders fixture](03_hands_on_azure_blob_delivery.md) for the Azure lab. The [AWS lab](#8-aws-s3-lab-one-raw-stage-many-datasets) and internal-stage recipes do not require Azure. **Outcome:** give a Snowflake role read access to specific datasets, inspect files through both dataset-scoped and shared raw stages, and distinguish RBAC, cloud access, parsing, and delivery failures.

This guide focuses on staging. It does not create a pipe; the AWS lab includes an optional, explicitly scoped `COPY INTO` bridge to two disposable raw tables to show how one stage can serve multiple tables. Continue with [file-format contracts](05_file_formats_and_parsing.md), [`COPY INTO` batch loading](06_copy_into_batch_loading.md), and [Snowpipe auto-ingest](07_snowpipe_file_auto_ingest.md), or return to the [ingestion overview](../Snowflake_ingestion.md).

## 1. Mental model: what a stage actually does

A **named external stage** is a schema object describing a cloud location and how Snowflake accesses it. Creating one does not upload, copy, or claim ownership of any files. A **named internal stage** is a schema object backed by Snowflake-managed file storage. Files only arrive when a client uploads them or Snowflake writes them there, for example during an unload.

```mermaid
flowchart LR
    P[Producer] -->|writes immutable files| B[(Cloud object storage)]
    V[Application verifier] -->|reads manifest and data| B
    V -->|records VERIFIED on success| L[(Delivery ledger)]
    R[Snowflake reader role] -->|USAGE on stage| S[Named external stage]
    S -->|URL and storage integration| I[Integration and cloud identity]
    I -->|cloud IAM and network allow read| B
    O[Batch orchestrator] -->|checks delivery state| L
    O -->|uses verified file list for loading| S
```

| Layer | Question it answers | Example | What it does not prove |
| --- | --- | --- | --- |
| Cloud storage | What finalized objects exist? | Azure Blob container | Whether all source offsets or files arrived |
| Integration | Which cloud identity and locations may a stage use? | `LAB_AZURE_ORDERS_INT` | Whether the cloud granted that identity access |
| Stage | What object prefix may this Snowflake role address through this entry point? | `@STAGE_LAB.INGEST.ORDERS_AZURE` | Whether files were verified or loaded |
| File format | How should Snowflake interpret the bytes it reads? | Gzip-compressed JSON Lines | Whether the JSON contains correct business data |
| Directory table | What files are registered in the stage's metadata catalog? | `DIRECTORY(@stage)` | Whether the catalog is current or the delivery complete |
| Verifier | Did the actual delivery match the source contract and manifest? | `VERIFIED` in an application ledger | Whether a Snowflake load later succeeded |

With the Azure lab, two finalized files can be listed and queried while the third is still missing. A partial upload is not the same thing as a finalized readable object, and an existing finalized object is not proof of a complete batch. `LIST`, `SELECT FROM @stage`, and directory refreshes do **not** consult the manifest. For batch gating versus early raw arrival with Snowpipe, see [delivery verification](01_files_in_object_storage.md#6-publish-complete-replayable-deliveries).

### 1.1 Choose a stage type

| Type | Address | Choose it when | Trade-off |
| --- | --- | --- | --- |
| User stage | `@~` | One user needs a scratch upload | No independent grants; not a shared service endpoint |
| Table stage | `@%ORDERS_RAW` | A table owner is running a one-table load | Coupled to ownership and lifecycle of the table; not a shared handoff |
| Named internal | `@STAGE_LAB.INGEST.ORDERS_UPLOAD` | A controlled client uploads local files; no external landing zone is required | Snowflake-managed file storage and its own lifecycle; not a replacement for a replay archive |
| Temporary named internal | `@ORDERS_SCRATCH` | Files can disappear with the current session | Connection pooling or a reconnect can lose access to the stage; do not make it the only durable copy |
| Named external | `@STAGE_LAB.INGEST.ORDERS_AZURE` | Producers already publish to object storage, or multiple systems need the original bytes | Requires cloud IAM, networking, retention and lifecycle management |
| Temporary named external | `@ORDERS_INSPECT` | A one-session inspection of an existing allowed path | Ending the session removes the reference, not the cloud objects |

**Architecture insight:** use the named stage to expose an existing ownership boundary, not to invent one. Ten stages over a bucket do not create ten independent cloud identities. If workloads must be isolated in the cloud even after a Snowflake policy mistake, use cloud-enforced boundaries as well.

### 1.2 How stage paths resolve

For this definition:

```text
stage URL:  azure://<account>.blob.core.windows.net/<container>/lab/<run>/landing/orders/
reference: @STAGE_LAB.INGEST.ORDERS_AZURE/orders-0042/data/partition=0/
blob key:  lab/<run>/landing/orders/orders-0042/data/partition=0/offsets=000000000000-000000000009.jsonl.gz
```

The path after `@stage` is relative to the stage URL. Do not repeat `lab/<run>/landing/orders/`. Use a trailing `/` on directory-like prefixes: `.../orders/` excludes `.../orders_backup/`, while `.../orders` can match both. Blob keys are case-sensitive; the unquoted SQL stage identifier is resolved as uppercase. These are prefixes, not a local filesystem: `../` is not parent traversal syntax for staged files. Use fully qualified stage names in jobs so the current schema cannot silently change the target.

## 2. Configuration reference and responsibility

### 2.1 Stage DDL

| Option or variant | Meaning and default | When to use it / what to avoid |
| --- | --- | --- |
| Name | `database.schema.stage`; unique within its schema | Choose stable, unquoted names. Put environment in the namespace or naming policy; keep batch IDs in paths, not object names. |
| `URL` | External storage path. Omitting the external location creates an internal stage. | Use a dataset prefix ending with `/`. Azure Blob and ADLS Gen2 use `azure://...blob.core.windows.net/...`, not `abfss://` or the `dfs` hostname. S3 uses `s3://`, GCS `gcs://`. |
| `RELATIVE_URL` | Literal path relative to the active base URL of a [multi-location storage integration](https://docs.snowflake.com/en/sql-reference/sql/create-stage#label-create-stage-externalstageparams); exclusive with `URL`. | Only with that integration type, not the standard integration below. Useful when switching configured base locations is a deliberate design; a relative reference does not replicate files or guarantee failover. |
| `STORAGE_INTEGRATION` | Reference to an account-level integration. No embedded cloud credential in the stage definition. | Default production choice for supported providers. Integration privileges govern who can define access points; a loader only needs privileges on its existing stage and associated objects. |
| `CREDENTIALS` | Authentication directly on the stage instead of `STORAGE_INTEGRATION`. No credential by default. | Azure: `AZURE_SAS_TOKEN`; S3: keys with optional temporary session token, or `AWS_ROLE` where supported. GCS uses storage integration for private storage. Use a short-lived, narrowly scoped token only for an approved exception; no values in source or logs. |
| `ENCRYPTION` | Internal: `SNOWFLAKE_FULL` (default, client + server), `SNOWFLAKE_SSE` (server only). External: provider-specific, generally `NONE` in the stage by default. | Choose internal encryption at creation; it cannot be changed in place. `SNOWFLAKE_FULL` supports Tri-Secret Secure; use the documented SSE requirements when serving presigned URLs. On Azure, `AZURE_CSE` requires a compatible client-side encryption setup and a `MASTER_KEY`. `NONE` on the Azure stage does not disable Azure storage service encryption at rest. |
| External AWS/GCS encryption | S3: `AWS_CSE` + `MASTER_KEY`, `AWS_SSE_S3`, or `AWS_SSE_KMS` with optional `KMS_KEY_ID`; GCS: `GCS_SSE_KMS` with optional `KMS_KEY_ID`. | Match the provider and operation. The KMS ID in these stage settings is for unload; it cannot grant decrypt access to existing objects. Review key policy and provider identity permissions separately. |
| `USE_PRIVATELINK_ENDPOINT` | Opt into supported outbound private connectivity. A stage can inherit it from its integration. | Provision and approve the endpoint first; for the Azure setup in this guide configure it on the integration and omit it on the stage. A private endpoint is not authorization. |
| `AWS_ACCESS_POINT_ARN`; `ENDPOINT` | AWS access point ARN pairs with an S3 access-point alias; `ENDPOINT` identifies the service for `s3compat://`. | Do not interchange native S3, S3-compatible storage, or OneLake. Review the [provider-specific syntax](https://docs.snowflake.com/en/sql-reference/sql/create-stage) and capability limits before using these variants. |
| `FILE_FORMAT` | `FORMAT_NAME = '...'` or inline `TYPE = ...` with type-specific options; mutually exclusive. Default is CSV. | Name/version it for a shared contract, or use inline for a simple isolated stage. A parser can be specified explicitly at the query/load site. `CUSTOM` is for unstructured files with a file processor, not a generic JSON parser. Put `ON_ERROR`, `FILES` and other load decisions in `COPY INTO`, not creation of the access point. |
| `DIRECTORY` | Optional catalog layered on the stage. `ENABLE` defaults to `FALSE`. | Enable only if a workflow needs queryable file inventory. The options and consequences are in [Recipe B](#recipe-b-build-and-refresh-a-file-catalog). |
| `COMMENT`, `TAG` | Optional metadata, not access control. Tags need an existing tag and permission to apply it. | Capture purpose, owner and classification; never put tokens, personal data or raw payloads in metadata. |
| `STAGE_UNDROP_RETENTION_TIME_IN_DAYS` | Recovery window for a dropped named internal stage; inherits unless set on the stage, subject to account minimum and edition limits. | Review before dropping; it is not object TTL. A dropped external stage follows its applicable data retention, not this internal-stage setting. |
| `TEMP` / `TEMPORARY` | Session-scoped stage; default is persistent. | Scratch only. Keep an independent durable copy of internal files and do not rely on reconnecting to a scratch stage. |
| `IF NOT EXISTS` | Leaves an existing stage as-is. | Good for a bootstrap where drift is checked afterwards; does not converge the URL, grants or parser config. |
| `OR REPLACE` | Replaces the stage; not a metadata patch. | Avoid in rerunnable production migrations. External files survive but dependencies and grants can be affected; internal files no longer belong to the replacement. |
| `CREATE OR ALTER`, `DEFINE`, `CLONE` | Converges supported properties, declares a stage in a DCM project, or clones stage configuration, respectively. | `CREATE OR ALTER` follows `ALTER STAGE` limitations; review desired state and applicability. `DEFINE` is not standalone SQL. Do not treat a clone as a byte backup or disaster recovery plan; see [clone behavior](https://docs.snowflake.com/en/user-guide/object-clone). |

### 2.2 Storage integration DDL and cloud authorization

| Setting | Why it exists | Design choice |
| --- | --- | --- |
| `TYPE = EXTERNAL_STAGE` | Selects the integration type for staged files | Not a network, notification, or API integration. |
| `STORAGE_PROVIDER` | Chooses `AZURE`, `S3`, or `GCS` for this pattern | Provider-specific identity and endpoint syntax still apply. |
| `ENABLED` | Availability of the integration; defaults to `TRUE` | `FALSE` blocks stage access through the integration. Inventory every referencing stage before using it as a kill switch. |
| `STORAGE_ALLOWED_LOCATIONS` | Allowlist of URLs for stages using this integration | Start with explicit prefixes. `('*')` widens the possible stage locations; cloud IAM may still deny them, but it no longer has the Snowflake path restriction as a second check. |
| `STORAGE_BLOCKED_LOCATIONS` | Additional explicit exclusions | Useful when a broader allowlist is necessary. A narrow allowlist is easier to audit than an expanding blocklist. |
| `AZURE_TENANT_ID` | Tenant in which the Azure service principal is authorized | Use the tenant of the target storage resources, not the publisher's user identity or subscription ID. |
| `STORAGE_AWS_ROLE_ARN`, `STORAGE_AWS_EXTERNAL_ID`, `STORAGE_AWS_OBJECT_ACL` | S3 IAM role to assume, optional external ID for trust, and optional cross-account object ownership ACL on writes | Reconcile trust with `DESC INTEGRATION`; grant bucket listing and object read only where required. Object ACLs are an unload concern; verify bucket ownership policy first. |
| `USE_PRIVATELINK_ENDPOINT`, `COMMENT` | Network route for supported integrations; operator-readable description | Network approval, IAM and stage grants are separate. Treat the comment as metadata, not proof of enforcement. |

**Four independent checks:** (1) the consumer has Snowflake stage and namespace privileges; (2) the stage owner can use the enabled integration and its URL is allowed; (3) the cloud principal can list/read the relevant objects; (4) Snowflake's network route is permitted. Encryption and parsing are further checks on the content path. Passing any one of these does not imply the rest pass.

| Role | Minimal access for this lab | Not needed by that role |
| --- | --- | --- |
| Integration administrator | Global `CREATE INTEGRATION`, then ownership or delegated management | Data-table access |
| Stage owner | Parent `USAGE`, schema `CREATE STAGE`, `USAGE` on integration; permissions for associated format and desired metadata | Azure admin rights |
| Runtime reader, external stage | Parent `USAGE`, `USAGE ON STAGE`; `USAGE` on the warehouse for staged `SELECT`; `USAGE` on separately referenced format | `CREATE STAGE`, `USAGE ON INTEGRATION`, cloud credentials |
| Runtime reader, named internal stage | Parent `USAGE`, `READ ON STAGE`; warehouse and format access when applicable | `WRITE ON STAGE` |
| Client uploader, named internal stage | `READ` then `WRITE` on the stage for delegated access, plus namespace access | Cloud account credentials |

An external-stage `USAGE` grant is not a read-only guarantee: cloud permissions determine which storage operations can succeed. Use a cloud **reader** for ingestion. Similarly, Azure container-scoped RBAC allows the principal to read within that container; a Snowflake prefix allowlist is an additional Snowflake boundary, not an Azure folder-level grant. Multiple Azure integrations do not imply independent cloud principals: inspect the actual Entra application and role assignments returned by your setup.

## 3. Hands-on: consume the three-file Azure delivery from Snowflake

### 3.1 Prepare the input and boundaries

1. Complete the cloud publish and `verify-cloud` steps in the [Azure lab](03_hands_on_azure_blob_delivery.md). Keep the storage account, container and `LAB_RUN_ID`, and do not run that lab's cleanup yet.
2. The three data keys must be under `lab/<run>/landing/orders/orders-0042/data/`; the control manifest is under `lab/<run>/control/orders/orders-0042/_manifest.json`. Use the exact keys printed by the publish step and recorded in its manifest.
3. Use a disposable Snowflake environment, existing lab user, and an Azure admin who can consent to the Entra application and assign resource-scoped data roles. Replace `<account>`, `<container>`, `<run>`, `<tenant-id>` and `<lab_user>` throughout. Use new lab object names if these already exist. Run blocks in order and stop on unexpected errors.
4. The example uses an authenticated network route already allowed by your policy. A **private container** (no anonymous reads) is not the same as a **private endpoint**. If the account requires private routing, use [Case 3](#case-3-private-connectivity-and-a-reversible-stage-migration); do not open public access to make this lab work.

### 3.2 Bootstrap Snowflake roles, database and compute

```sql
USE ROLE SECURITYADMIN;
CREATE ROLE LAB_STAGE_OWNER;
CREATE ROLE LAB_STAGE_READER;
GRANT ROLE LAB_STAGE_OWNER TO ROLE SYSADMIN;
GRANT ROLE LAB_STAGE_READER TO ROLE SYSADMIN;
GRANT ROLE LAB_STAGE_OWNER TO USER <lab_user>;
GRANT ROLE LAB_STAGE_READER TO USER <lab_user>;

USE ROLE SYSADMIN;
CREATE DATABASE STAGE_LAB;
CREATE SCHEMA STAGE_LAB.INGEST;
CREATE WAREHOUSE LAB_STAGE_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

GRANT USAGE ON DATABASE STAGE_LAB TO ROLE LAB_STAGE_OWNER;
GRANT USAGE ON DATABASE STAGE_LAB TO ROLE LAB_STAGE_READER;
GRANT USAGE ON SCHEMA STAGE_LAB.INGEST TO ROLE LAB_STAGE_OWNER;
GRANT USAGE ON SCHEMA STAGE_LAB.INGEST TO ROLE LAB_STAGE_READER;
GRANT CREATE STAGE, CREATE FILE FORMAT ON SCHEMA STAGE_LAB.INGEST
  TO ROLE LAB_STAGE_OWNER;
GRANT USAGE ON WAREHOUSE LAB_STAGE_WH TO ROLE LAB_STAGE_READER;
```

`CREATE ROLE` separates deployment and runtime permissions. The role grants to `SYSADMIN` connect the custom roles to the usual administration hierarchy; the user grants let one learner switch between them. In production, assign roles to separate deployment/runtime identities. Database and schema `USAGE` allow name resolution, not creation. The owner can create only the two object types needed in this schema. The warehouse starts suspended, resumes for queries, and suspends after 60 idle seconds; it incurs compute cost when running. The reader can use it, not administer it.

### 3.3 Create and authorize the integration

```sql
USE ROLE ACCOUNTADMIN;

CREATE STORAGE INTEGRATION LAB_AZURE_ORDERS_INT
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'AZURE'
  ENABLED = TRUE
  AZURE_TENANT_ID = '<tenant-id>'
  STORAGE_ALLOWED_LOCATIONS =
    ('azure://<account>.blob.core.windows.net/<container>/lab/<run>/landing/orders/')
  COMMENT = 'Lab only: Azure orders data, no control manifests';

DESC STORAGE INTEGRATION LAB_AZURE_ORDERS_INT;
GRANT USAGE ON INTEGRATION LAB_AZURE_ORDERS_INT TO ROLE LAB_STAGE_OWNER;
```

Only the integration step needs an integration administrator. `DESC` returns `AZURE_CONSENT_URL` and `AZURE_MULTI_TENANT_APP_NAME`. Have the Entra administrator review and accept the consent request in the correct tenant. Locate the resulting **service principal object ID** in Enterprise Applications, not the application/client ID, and confirm the application corresponds to Snowflake's output. Consent is not a storage role assignment; app creation and role propagation can take time.

In Azure CLI, as the Azure administrator (use the same account/container as the producer):

```bash
export AZURE_RESOURCE_GROUP='<lab-resource-group>'
export AZURE_STORAGE_ACCOUNT='<account>'
export AZURE_CONTAINER='<container>'
export SNOWFLAKE_SP_OBJECT_ID='<entra-service-principal-object-id>'

ACCOUNT_RESOURCE_ID="$(az storage account show \
  --resource-group "$AZURE_RESOURCE_GROUP" \
  --name "$AZURE_STORAGE_ACCOUNT" \
  --query id --output tsv)" &&
CONTAINER_SCOPE="${ACCOUNT_RESOURCE_ID}/blobServices/default/containers/${AZURE_CONTAINER}" &&
az role assignment create \
  --assignee-object-id "$SNOWFLAKE_SP_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role 'Storage Blob Data Reader' \
  --scope "$CONTAINER_SCOPE" \
  --query id --output tsv
```

Record the returned role assignment ID for cleanup **if the lab created the assignment**. `az storage account show` resolves the full ARM ID in the active Azure subscription; `--scope` restricts the data role to the container; `--assignee-object-id` addresses the exact principal. `Storage Blob Data Reader` allows listing/reading without adding write or delete. A successful role assignment does not prove the absence of broader inherited roles; review those too.

Use the integration owner to test `list` at the exact allowlisted location:

```sql
SELECT SYSTEM$VALIDATE_STORAGE_INTEGRATION(
  'LAB_AZURE_ORDERS_INT',
  'azure://<account>.blob.core.windows.net/<container>/lab/<run>/landing/orders/',
  'unused-for-list.txt',
  'list'
);
```

Check the returned `status`, not just SQL execution success. The third argument is a required test filename; listing does not require that file. `read` needs an existing file; `write` needs a name that does not exist; `delete` and `all` can modify storage. Use `list` here and a staged query for the real byte-read test. If networking is private, verify the real stage path under the runtime role rather than inferring network success from configuration.

### 3.4 Define the parser and the stage

```sql
USE ROLE LAB_STAGE_OWNER;
USE SECONDARY ROLES NONE;

CREATE FILE FORMAT STAGE_LAB.INGEST.ORDERS_JSONL_GZ_V1
  TYPE = JSON
  COMPRESSION = GZIP
  MULTI_LINE = FALSE
  STRIP_OUTER_ARRAY = FALSE;

CREATE STAGE STAGE_LAB.INGEST.ORDERS_AZURE
  URL = 'azure://<account>.blob.core.windows.net/<container>/lab/<run>/landing/orders/'
  STORAGE_INTEGRATION = LAB_AZURE_ORDERS_INT
  FILE_FORMAT = (FORMAT_NAME = 'STAGE_LAB.INGEST.ORDERS_JSONL_GZ_V1')
  DIRECTORY = (ENABLE = FALSE)
  COMMENT = 'Read-only lab input: verified orders deliveries';

GRANT USAGE ON STAGE STAGE_LAB.INGEST.ORDERS_AZURE TO ROLE LAB_STAGE_READER;
GRANT USAGE ON FILE FORMAT STAGE_LAB.INGEST.ORDERS_JSONL_GZ_V1
  TO ROLE LAB_STAGE_READER;

DESC STAGE STAGE_LAB.INGEST.ORDERS_AZURE;
SHOW GRANTS ON STAGE STAGE_LAB.INGEST.ORDERS_AZURE;
```

`TYPE = JSON` exposes each parsed value as `$1`. `COMPRESSION = GZIP` matches the published bytes; the filename suffix alone does not configure parsing. `MULTI_LINE = FALSE` matches one JSON document per line; `STRIP_OUTER_ARRAY = FALSE` preserves arrays rather than treating array elements as separate records. The stage default binds the named contract; `DIRECTORY` is off because direct access does not require a separate inventory. `DESC` verifies configuration, while `SHOW GRANTS` verifies Snowflake grants; neither proves Azure access. The comment describes intended use, **not an enforceable `VERIFIED` gate**.

### 3.5 Prove access under the runtime role

```sql
USE ROLE LAB_STAGE_READER;
USE SECONDARY ROLES NONE;
USE WAREHOUSE LAB_STAGE_WH;
ALTER SESSION SET QUERY_TAG = 'stage_lab:orders_access_smoke';

LIST @STAGE_LAB.INGEST.ORDERS_AZURE/orders-0042/data/
  PATTERN = '.*[.]jsonl[.]gz$';

SELECT METADATA$FILENAME AS source_file,
       METADATA$FILE_ROW_NUMBER AS source_row,
       f.$1:order_id::STRING AS order_id
FROM @STAGE_LAB.INGEST.ORDERS_AZURE/orders-0042/data/
  (FILE_FORMAT => 'STAGE_LAB.INGEST.ORDERS_JSONL_GZ_V1',
   PATTERN => '.*[.]jsonl[.]gz$') f
ORDER BY source_file, source_row
LIMIT 6;

SELECT METADATA$FILENAME AS source_file,
       COUNT(*) AS parsed_rows,
       COUNT(DISTINCT f.$1:order_id::STRING) AS distinct_orders
FROM @STAGE_LAB.INGEST.ORDERS_AZURE/orders-0042/data/
  (PATTERN => '.*[.]jsonl[.]gz$') f
GROUP BY source_file
ORDER BY source_file;

ALTER SESSION UNSET QUERY_TAG;
```

`USE SECONDARY ROLES NONE` prevents secondary admin roles from making the reader test pass; also make sure the reader does not inherit higher roles. `LIST` applies the path first and then filters listed names using the regex; `[.]` matches a literal dot. The first query explicitly selects a named format, the second inherits the stage default. Metadata columns identify the file and row, not a business key or source offset. The query tag groups diagnostic statements without logging payloads. `LIMIT` is for display, not a guarantee of capped scan cost.

**Pass criteria:** `LIST` returns exactly the three data keys; the grouped query returns three files with **10 parsed rows and 10 distinct orders each**, totaling 30. The manifest's `files[].key` is batch-relative (`data/partition=0/...`): prepend `orders-0042/` to obtain the stage-relative key, or `lab/<run>/landing/orders/orders-0042/` to obtain the blob key. Remove the provider/URL prefix from listed names before comparison; compare `size` with `files[].bytes`, which counts compressed bytes. A run with two readable files can still produce successful SQL and only 20 rows; that is a failed lab acceptance check, not a pipeline success. The verifier still checks bytes/contract, and only the loader can produce load results for a target table.

**Negative checks, lab only:**

- **Snowflake RBAC:** as `LAB_STAGE_READER` with secondaries disabled, run `CREATE STAGE STAGE_LAB.INGEST.READER_MUST_NOT_CREATE;`. Expect a privilege error. If it succeeds, stop: inspect role inheritance and grants, then have the lab owner/admin remove the unexpected empty stage.
- **Path policy:** as `LAB_STAGE_OWNER`, attempt to create a disposable stage using the lab integration but set its URL to `.../lab/<run>/control/orders/` (use the full Azure URL). Expect rejection because the control prefix is outside the allowlist. If it succeeds, stop and inspect the integration before using either stage.
- **Lookup versus read:** run `LIST` on `.../orders-0042/data/partition=99/`. Expect zero files, not a permission exception. Correct the path and rerun. Do not interpret absence as a retryable read error without checking the expected keys.
- **IAM:** in a disposable environment without inherited access, `LIST` should fail before granting the Azure reader role and succeed afterward. Do not revoke a shared role to exercise this. A successful listing followed by a failed named-file read points to a different layer; check the read permission, storage tier and parser.

## 4. Cookbook

### Recipe A: find one file without scanning an entire landing zone

```sql
LIST @STAGE_LAB.INGEST.ORDERS_AZURE/orders-0042/data/partition=0/;

SELECT METADATA$FILENAME, METADATA$FILE_ROW_NUMBER, f.$1:order_id::STRING
FROM @STAGE_LAB.INGEST.ORDERS_AZURE/orders-0042/data/partition=0/offsets=000000000000-000000000009.jsonl.gz
  (PATTERN => '.*offsets=000000000000-000000000009[.]jsonl[.]gz$') f
ORDER BY METADATA$FILE_ROW_NUMBER;
```

**Trap:** `LIST @stage PATTERN = '.*partition=0/.*'` feels equivalent. It may return the same names but lists the broader stage path before filtering, and can mix files from different runs. Address the smallest known prefix; match the filename exactly in the query if siblings share its prefix. Compare the returned 10 rows and filename with the manifest, not just a successful query status. The narrower addressing is less convenient for browsing across deliveries; use a catalog for that separate requirement.

### Recipe B: build and refresh a file catalog

Use a **second** stage so the runtime experiment remains independent of the catalog:

```sql
USE ROLE LAB_STAGE_OWNER;
CREATE STAGE STAGE_LAB.INGEST.ORDERS_CATALOG
  URL = 'azure://<account>.blob.core.windows.net/<container>/lab/<run>/landing/orders/'
  STORAGE_INTEGRATION = LAB_AZURE_ORDERS_INT
  DIRECTORY = (ENABLE = TRUE REFRESH_ON_CREATE = FALSE AUTO_REFRESH = FALSE);

GRANT USAGE ON STAGE STAGE_LAB.INGEST.ORDERS_CATALOG TO ROLE LAB_STAGE_READER;

ALTER STAGE STAGE_LAB.INGEST.ORDERS_CATALOG
  REFRESH SUBPATH = 'orders-0042/data/';

USE ROLE LAB_STAGE_READER;
USE WAREHOUSE LAB_STAGE_WH;
SELECT RELATIVE_PATH, SIZE, LAST_MODIFIED
FROM DIRECTORY(@STAGE_LAB.INGEST.ORDERS_CATALOG)
WHERE STARTSWITH(RELATIVE_PATH, 'orders-0042/data/')
ORDER BY RELATIVE_PATH;
```

| Setting / command | Behavior | Decision |
| --- | --- | --- |
| `ENABLE = TRUE` | Activates the stage's metadata catalog | Needed for SQL joins/inventory, not for `LIST` or `COPY INTO`. Can enable an existing supported stage via `ALTER STAGE ... SET DIRECTORY`. |
| `REFRESH_ON_CREATE` | For supported external providers, one-time initial registration; default `TRUE` | Use `FALSE` for a broad or large path; Snowflake recommends it when approaching one million files. Refresh bounded paths in controlled steps. |
| `AUTO_REFRESH` | Default `FALSE`. Keeps inventory updated automatically on supported stages; external refresh relies on configured cloud notifications. | Use if freshness justifies notifications, backlog monitoring and charges. For Azure/GCS supply the documented `NOTIFICATION_INTEGRATION`; S3 can use `AWS_SNS_TOPIC` where applicable. These are not storage credentials. Internal stages have their own refresh configuration. |
| `REFRESH [SUBPATH = '...']` | Synchronizes catalog metadata for the full stage or one relative subpath (adds/updates/removes entries) | Prefer narrow refreshes; a full refresh can list a large path. It neither uploads nor loads files. |
| `DIRECTORY(@stage)` | Queries registered metadata including relative path, size and timestamps | Treat the result as an inventory snapshot, not delivery evidence. Preserve support for stale or missing registrations. |

**Failure drill:** before the first `REFRESH`, compare a successful data `LIST` with the empty catalog; after the refresh expect three entries. If `LIST` sees a new finalized file and `DIRECTORY` does not, first investigate refresh timing and notifications. Do not republish files or mark a batch verified just to repair a stale index. Catalog `MD5`/`ETAG` and `LIST`'s `md5` have provider-specific semantics; do not substitute them for the verifier's contract-defined checksum.

### Recipe C: receive local files into a named internal stage

Generate the following CSV in an empty scratch directory. The recipe uses this CSV instead of the Azure lab's gzip JSON Lines fixture so it also demonstrates a different stage parser default:

```bash
printf '%s\n' 'order_id,amount' 'O-0-0000,12.50' 'O-0-0001,18.75' > orders_sample.csv
pwd
```

Use a client supporting local `PUT`/`GET` (for example Snowflake CLI). The client must see the **absolute** source path. Ensure the local download directory already exists. The following commands reuse the Snowflake lab roles and warehouse, not Azure:

```sql
USE ROLE LAB_STAGE_OWNER;
CREATE STAGE STAGE_LAB.INGEST.ORDERS_UPLOAD
  ENCRYPTION = (TYPE = 'SNOWFLAKE_FULL')
  FILE_FORMAT = (TYPE = CSV SKIP_HEADER = 1 COMPRESSION = AUTO)
  COMMENT = 'Controlled local sample upload';
GRANT READ ON STAGE STAGE_LAB.INGEST.ORDERS_UPLOAD TO ROLE LAB_STAGE_READER;

PUT file:///<absolute-directory>/orders_sample.csv
  @STAGE_LAB.INGEST.ORDERS_UPLOAD/run_001/
  AUTO_COMPRESS = TRUE SOURCE_COMPRESSION = NONE OVERWRITE = FALSE PARALLEL = 4;

USE ROLE LAB_STAGE_READER;
USE WAREHOUSE LAB_STAGE_WH;
LIST @STAGE_LAB.INGEST.ORDERS_UPLOAD/run_001/;
SELECT f.$1::STRING AS order_id, f.$2::NUMBER(12,2) AS amount
FROM @STAGE_LAB.INGEST.ORDERS_UPLOAD/run_001/
  (PATTERN => '.*orders_sample[.]csv[.]gz$') f
ORDER BY order_id;

GET @STAGE_LAB.INGEST.ORDERS_UPLOAD/run_001/
  file:///<absolute-download-directory>/
  PATTERN = '.*orders_sample[.]csv[.]gz$';
```

Replace `<absolute-directory>` with the absolute path **without its leading slash**, since the URI already includes it. `SKIP_HEADER` skips the CSV header; format `COMPRESSION = AUTO` lets Snowflake recognize the gzip created by `AUTO_COMPRESS`. `SOURCE_COMPRESSION = NONE` declares this source uncompressed; `OVERWRITE = FALSE` avoids intentionally replacing matching staged files, but check the per-file `PUT` output for uploads/skips/errors. `PARALLEL` controls client upload concurrency. `GET` downloads staged files, not query results, and optionally filters them with `PATTERN`. Expect one gzip file and the two sample rows; download preserves its gzip representation.

**Bad:** use this scratch stage as the only copy of every input because `PUT` is easy. **Good:** use bounded run prefixes and an explicit retention/cleanup owner; keep an external durable copy if recovery requires it. This adds an extra copy or workflow, but avoids tying the replay window to the stage lifetime. SQL `PUT`/`GET` target internal storage; use provider tooling for direct work with external objects. `REMOVE @internal_stage/<specific-key>` deletes a staged object and needs write access; never put an unscoped `REMOVE @stage` into a routine recovery script.

### Recipe D: inspect and change stage metadata without replacing the object

```sql
USE ROLE LAB_STAGE_OWNER;
SHOW STAGES LIKE 'ORDERS%' IN SCHEMA STAGE_LAB.INGEST;
DESCRIBE STAGE STAGE_LAB.INGEST.ORDERS_AZURE;
SHOW GRANTS ON STAGE STAGE_LAB.INGEST.ORDERS_AZURE;

ALTER STAGE STAGE_LAB.INGEST.ORDERS_AZURE
  SET COMMENT = 'Azure orders landing; data prefix only; platform owner';
```

`SHOW STAGES` inventories objects visible to the active role; `LIKE` uses SQL wildcards, not the Java regex used by `LIST`. `DESCRIBE` (`DESC`) inspects one definition and its properties. `SHOW GRANTS` lists grants on that object. `ALTER ... SET COMMENT` updates only the description. `SET TAG`/`UNSET TAG` manage classification metadata. `RENAME TO` changes the reference, not the cloud location; review dependents. `ALTER STAGE ... SET URL` is possible but can invalidate event-driven pipe or external-table configuration. For a live path migration, use the cutover in Case 3.

### Recipe E: translate the stage to S3 or GCS

The lab's dataset boundary and parser stay the same; the cloud trust setup changes. Below, assume the destination buckets exist and the same files are already published there. Run the integration DDL as the integration administrator, authorize it in the provider, grant the stage owner integration usage, then reuse the lab's stage/format roles.

```sql
CREATE STORAGE INTEGRATION LAB_S3_ORDERS_INT
  TYPE = EXTERNAL_STAGE STORAGE_PROVIDER = 'S3' ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::<aws-account-id>:role/<snowflake-read-role>'
  STORAGE_ALLOWED_LOCATIONS = ('s3://<orders-bucket>/landing/orders/');
DESC STORAGE INTEGRATION LAB_S3_ORDERS_INT;
GRANT USAGE ON INTEGRATION LAB_S3_ORDERS_INT TO ROLE LAB_STAGE_OWNER;

CREATE STORAGE INTEGRATION LAB_GCS_ORDERS_INT
  TYPE = EXTERNAL_STAGE STORAGE_PROVIDER = 'GCS' ENABLED = TRUE
  STORAGE_ALLOWED_LOCATIONS = ('gcs://<orders-bucket>/landing/orders/');
DESC STORAGE INTEGRATION LAB_GCS_ORDERS_INT;
GRANT USAGE ON INTEGRATION LAB_GCS_ORDERS_INT TO ROLE LAB_STAGE_OWNER;
```

- **S3:** the target IAM role must exist. Use the `STORAGE_AWS_IAM_USER_ARN` and `STORAGE_AWS_EXTERNAL_ID` output to configure AWS `sts:AssumeRole` trust. Bound `s3:ListBucket` by the required prefix and `s3:GetObject` by object ARN; review KMS permissions for encrypted reads. See [S3 integration setup](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration).
- **GCS:** grant the `STORAGE_GCP_SERVICE_ACCOUNT` described by the integration the required bucket/object access (`storage.objects.list` and `storage.objects.get` for read operations, plus any documented setup-specific permissions). Use a dedicated bucket if the required listing boundary would otherwise be too broad. See [GCS integration setup](https://docs.snowflake.com/en/user-guide/data-load-gcs-config).

```sql
USE ROLE LAB_STAGE_OWNER;
CREATE STAGE STAGE_LAB.INGEST.ORDERS_S3
  URL = 's3://<orders-bucket>/landing/orders/'
  STORAGE_INTEGRATION = LAB_S3_ORDERS_INT
  FILE_FORMAT = (FORMAT_NAME = 'STAGE_LAB.INGEST.ORDERS_JSONL_GZ_V1');
CREATE STAGE STAGE_LAB.INGEST.ORDERS_GCS
  URL = 'gcs://<orders-bucket>/landing/orders/'
  STORAGE_INTEGRATION = LAB_GCS_ORDERS_INT
  FILE_FORMAT = (FORMAT_NAME = 'STAGE_LAB.INGEST.ORDERS_JSONL_GZ_V1');
GRANT USAGE ON STAGE STAGE_LAB.INGEST.ORDERS_S3 TO ROLE LAB_STAGE_READER;
GRANT USAGE ON STAGE STAGE_LAB.INGEST.ORDERS_GCS TO ROLE LAB_STAGE_READER;
```

Verify one cloud at a time under the runtime role: list the fixture batch, query one exact file, and compare the expected files and rows. The abbreviated provider steps do not provision IAM, buckets, endpoints, or cross-cloud transfer. Price storage requests, region-to-region/cloud-to-cloud transfer and latency before using a cross-cloud path; similar syntax does not imply similar network support or cost.

## 5. Production casebook and architecture decisions

### Case 1: regulated orders batch, no partial loading

**Requirement:** raw loading cannot start until every file in the contract is verified. Platform owns the integration and stage, producer owns immutable publication, verifier owns delivery state, loader owns reconciliation. The loader must not write or delete landing objects.

**Bad approach:** use one stage for the entire container and trigger ingestion whenever `LIST @stage` returns any files. In the example it can start with two of three files. A suffix filter may exclude `_manifest.json`, but cannot enforce completeness or isolation.

```sql
-- Anti-pattern: treating nonempty output as permission to start the load.
LIST @ORDERS_PROD.INGEST.ALL_INGEST PATTERN = '.*[.]jsonl[.]gz$';
```

**Good approach:** deploy the Azure lab pattern with stable production names, a dataset-only allowlist and cloud reader, and no active event consumer on that prefix. As the integration administrator create/authorize the equivalent `AZURE_ORDERS_PROD_INT`; as the deployment role (with schema creation privileges, the versioned format and integration `USAGE` already provisioned):

```sql
CREATE STAGE ORDERS_PROD.INGEST.ORDERS_LANDING
  URL = 'azure://<account>.blob.core.windows.net/<orders-data-container>/landing/orders/'
  STORAGE_INTEGRATION = AZURE_ORDERS_PROD_INT
  FILE_FORMAT = (FORMAT_NAME = 'ORDERS_PROD.INGEST.ORDERS_JSONL_GZ_V1')
  DIRECTORY = (ENABLE = FALSE)
  COMMENT = 'Orders live input; reader only; manifest verification outside Snowflake stage';

GRANT USAGE ON STAGE ORDERS_PROD.INGEST.ORDERS_LANDING TO ROLE ORDERS_LOADER;
```

Use the following orchestration logic, not the current contents of `LIST`, to scope loading:

```text
1. Look up (dataset, batch_id, manifest_version) in the verifier ledger.
2. If not VERIFIED: do not start a load. Wait within the delivery SLA;
   on expiry record and alert on the exact missing or invalid keys.
3. If VERIFIED: validate that every expected key has the configured stage
   prefix; strip that prefix once to derive the exact stage-relative paths.
4. Submit only those files to the batch loader. Do not accept arbitrary
   stage names or SQL fragments from the manifest.
5. Reconcile load outcomes with the same manifest version before release.
```

Lock the delivery or otherwise make orchestration retries idempotent. Protect against changes between verification and load with immutable keys and cloud controls that prevent overwrites; recording a checksum once does not pin what a later stage read will see. Keep access to the manifest with the verifier, ideally via a separate control container if it must be isolated at the Azure layer.

**Trade-off:** stronger completeness and clearer audits at the cost of verification reads and waiting for the slowest dependency. A low-latency workload that tolerates partial raw arrival can use Snowpipe with downstream release gating instead; that is a different contract.

**Verification:** delay partition 2. Stage sees two files, verifier is not `VERIFIED`, no load starts. Publish and verify the third file and verify the loader receives exactly the three allowed keys. Check that a late unrelated file under the same prefix is not included.

**Architecture insight:** the stage is the allowed address space; the verified manifest is the load's permitted input set.

### Case 2: partner access and replay without mutating the live feed

**Requirement:** external partner exports and historical corrections have separate ownership and retention. The replay operator must not be able to read the live prefix through the replay stage or start a production load by merely publishing files.

**Bad approach:** reuse an `ALL_INGEST` stage scoped at the storage account's broadest shared container, share its grant with all teams, and replay by pointing the live stage at a backfill path. That changes the meaning of the live endpoint for every consumer at once. A naming convention (`partner_a/`, `replay/`) is not a role boundary.

**Good approach:** provision dedicated containers for partner data and replay; grant cloud readers only where required, check whether Snowflake is using the same Entra principal, and split tenants/accounts or adopt a reviewed identity/authorization design if hard identity isolation is mandatory. A replay operator should use a separate runtime role with no inherited live-stage privilege and a separate replay table. Provision the integrations following §3.3, each with a single matching URL, then create both stages from the deployment role(s):

```sql
CREATE STAGE ORDERS_PROD.INGEST.PARTNER_A_IN
  URL = 'azure://<account>.blob.core.windows.net/<partner-a-container>/deliveries/orders/'
  STORAGE_INTEGRATION = AZURE_PARTNER_A_INT
  FILE_FORMAT = (FORMAT_NAME = 'ORDERS_PROD.INGEST.ORDERS_JSONL_GZ_V1');

CREATE STAGE ORDERS_PROD.INGEST.ORDERS_REPLAY
  URL = 'azure://<account>.blob.core.windows.net/<orders-replay-container>/replay/orders/'
  STORAGE_INTEGRATION = AZURE_ORDERS_REPLAY_INT
  FILE_FORMAT = (FORMAT_NAME = 'ORDERS_PROD.INGEST.ORDERS_JSONL_GZ_V1');

GRANT USAGE ON STAGE ORDERS_PROD.INGEST.PARTNER_A_IN TO ROLE PARTNER_A_LOADER;
GRANT USAGE ON STAGE ORDERS_PROD.INGEST.ORDERS_REPLAY TO ROLE ORDERS_REPLAY_OPERATOR;
```

Use these definitions only for a partner with the same parser contract; create a separately versioned format otherwise. Give each runtime role the namespace, format and warehouse privileges it needs, not integration usage. Publish corrections under a new replay run, verify the replay manifest, record `original_batch_id` and `replay_id`, then compare replay output before promoting a correction. For a historical run, check storage tier and retention before promising a replay SLA; an archive object may need restoration even if still listed.

**Trade-off:** extra grants, more inventory, possibly an extra retained copy. If the same immutable originals can be reused safely, a separate read-only stage and isolated replay target might avoid the copy. If stronger cloud separation or a different retention policy is required, the separate container earns its cost.

**Verification:** as the replay role with secondaries disabled, `LIST` the replay stage, then list the partner and live stages; expect only the replay request to succeed. Confirm a replay sentinel is not visible to live consumers and no live ingestion registration covers the replay path. Check cloud audit logs for the effective principal rather than assuming it from integration names.

**Architecture insight:** isolate by permission and lifecycle, not by whether a path contains the word `replay`.

### Case 3: private connectivity and a reversible stage migration

**Requirement:** migrate an existing Azure dataset to an approved private route, without breaking the live endpoint during setup. Confirm Snowflake account/edition/region support and the Azure network policy before running the provisioning step.

**Bad approach:** change the URL or integration on the current stage and disable the old route immediately. Successful `ALTER STAGE` does not prove the endpoint was approved or that the runtime can read files. For event consumers it may also leave notification filters pointing at the old location.

```sql
-- Anti-pattern: switching the live reference before canary reads.
-- Do not run this as part of the migration.
ALTER STAGE ORDERS_PROD.INGEST.ORDERS_LANDING
  SET STORAGE_INTEGRATION = AZURE_ORDERS_PRIVATE_INT;
```

**Good approach:** create a parallel stage and leave the old stage untouched. As the network/integration administrator:

```sql
USE ROLE ACCOUNTADMIN;
SELECT SYSTEM$PROVISION_PRIVATELINK_ENDPOINT(
  '/subscriptions/<subscription>/resourceGroups/<resource-group>/providers/Microsoft.Storage/storageAccounts/<account>',
  '<account>.blob.core.windows.net',
  'blob'
);
```

The first argument selects the Azure resource; the hostname is the Blob endpoint the integration will use; `'blob'` selects the Blob subresource. Approve the pending connection on the Azure storage account, then check Snowflake's endpoint information. Do not treat provisioning as approval.

```sql
SELECT SYSTEM$GET_PRIVATELINK_ENDPOINTS_INFO();

CREATE STORAGE INTEGRATION AZURE_ORDERS_PRIVATE_INT
  TYPE = EXTERNAL_STAGE STORAGE_PROVIDER = 'AZURE' ENABLED = TRUE
  AZURE_TENANT_ID = '<tenant-id>'
  STORAGE_ALLOWED_LOCATIONS =
    ('azure://<account>.blob.core.windows.net/<orders-data-container>/landing/orders/')
  USE_PRIVATELINK_ENDPOINT = TRUE;

DESC STORAGE INTEGRATION AZURE_ORDERS_PRIVATE_INT;
GRANT USAGE ON INTEGRATION AZURE_ORDERS_PRIVATE_INT TO ROLE ORDERS_STAGE_OWNER;
```

Wait for `APPROVED`. Confirm Entra consent and read-only cloud IAM as in §3.3, reusing existing approved assignments only when they match the effective identity and intended scope. Then, as `ORDERS_STAGE_OWNER`:

```sql
CREATE STAGE ORDERS_PROD.INGEST.ORDERS_LANDING_V2
  URL = 'azure://<account>.blob.core.windows.net/<orders-data-container>/landing/orders/'
  STORAGE_INTEGRATION = AZURE_ORDERS_PRIVATE_INT
  FILE_FORMAT = (FORMAT_NAME = 'ORDERS_PROD.INGEST.ORDERS_JSONL_GZ_V1');
GRANT USAGE ON STAGE ORDERS_PROD.INGEST.ORDERS_LANDING_V2 TO ROLE ORDERS_LOADER;
```

The stage inherits the route from the integration; do not set a competing stage endpoint property. Run `LIST` and a staged query on one known delivery as `ORDERS_LOADER`. Compare exact filenames, records and expected route using platform/cloud telemetry. For batch cutover, pause scheduling, drain in-flight work, reconcile by manifest version, update the configured stage, and resume one writer. Roll back to the old reference only while policy allows that route, after reconciling work already submitted. For Snowpipe or auto-refresh objects, separately validate cloud message routing and reconcile events across the cutover; two active consumers on the same files are not a safe default.

**Trade-off:** parallel infrastructure, endpoint/data-processing charges and more cutover work, in return for a verifiable migration and rollback point. A private route does not justify a broader IAM grant. If policy forbids the old route after cutover, plan rollback to a last-known-good **private** route rather than re-enabling public access.

**Verification:** exercise a test migration against known immutable files; record endpoint approval, stage URL/grants, query IDs and reconciliation at the cutover boundary. An unapproved endpoint should fail in the non-production fixture; once approved, the same runtime role should read without a permissions expansion.

**Architecture insight:** change routing, permissions and consumer position as separately verified steps. A stage declaration is not a connectivity test.

### Decision record: what would make you choose differently?

| Decision | Prefer | Choose the alternative when | Revisit when |
| --- | --- | --- | --- |
| Where the original files live | External landing with producer-owned publication | Internal stage when a controlled client owns the upload and Snowflake is the only consumer | A second consumer, audit requirement, or longer replay window appears |
| How to divide stage access | Stable stages per ownership/contract boundary, shared integration only within the same trust boundary | Dedicated integration scopes and cloud-enforced isolation when revocation, retention or sensitivity differ | A single grant change is starting to affect unrelated teams |
| How to select one batch | Verified manifest, mapped to exact relative keys | Per-file event consumption when individual files are independently valid and downstream can tolerate incomplete raw arrival | An SLA changes from fast arrival to whole-batch atomicity, or vice versa |
| How to query inventory | Scoped `LIST` for operational checks | Directory table when SQL reconciliation genuinely needs catalog joins or repeated inventory queries | Catalog lag, refresh cost or object count exceed the agreed budget |
| How to change an active stage | In-place metadata-only change; parallel endpoint for a path/route migration | In-place URL change only after verifying dependencies and handling downtime/reconciliation | A pipe, external table, or new team starts depending on the name |

## 6. Operations: identify the failing layer

| Symptom | First check | Action / evidence |
| --- | --- | --- |
| Stage missing or not authorized | `CURRENT_ROLE()`, qualified name, schema/database and stage grants | Rerun as the actual runtime identity with secondaries disabled. Do not add a blanket admin role. |
| `CREATE STAGE` rejects the location | `DESC STORAGE INTEGRATION`; scheme, tenant, case, trailing slash, allow/block list | Correct the URL or request a reviewed scope change; do not replace the allowlist with `*`. |
| Cloud `403` or authorization error | Stage owner's integration `USAGE`, cloud principal/object ID, role assignments, firewall/private endpoint, propagation | Compare a known-good list and known single-file read; record provider error and Snowflake query ID. Do not rotate credentials blindly. |
| Empty but successful `LIST` | Exact published key and relative prefix; temporarily remove regex within the narrow path | Distinguish wrong prefix, missing delivery and filter mismatch. Check producer and verifier, not just Snowflake. |
| `LIST` succeeds but reading fails | One exact object, parser/compression, object tier, object read and encryption/KMS permissions | Listing metadata is cheaper and uses a different operation than reading bytes. Compare with verifier or restore archived objects as policy allows. |
| A successful query returns only 20 rows | Required keys and verifier state; group by filename | Hold publication, identify the missing file, then reconcile. Do not treat SQL success as data completeness. |
| Catalog disagrees with `LIST` | Refresh freshness, notification queue and registered scope | Run a narrow refresh or fix event routing. Don't conflate inventory lag and failed delivery. |
| Load stops after DDL | Compare stage/integration identity and URL, grants, dependents and notification scope | Restore the reviewed configuration or cut back with reconciliation. Recreating an integration can change the object reference used by stages. |

### Monitoring and cost

- **Access SLI:** execute a scoped `LIST` and a staged read of a small known object under the runtime role. Track success and latency separately. Use the exact path and tag; avoid periodic root scans. A sentinel check says the path works, not that today's batch arrived.
- **Delivery SLI:** independently measure time from expected delivery to `VERIFIED` and count missing/mismatched keys. The data owner defines the alert window. Compare against load history only after actual loading.
- **Inventory freshness:** if you enabled directory tables, track time since expected file registration and alert on sustained catalog/storage disagreement. Metadata refreshes and cloud messages have their own cost/latency.
- **Cost:** measure object list/read requests, cross-region/cloud data transfer, warehouse use for staged SELECT, managed file storage for internal stages and private connectivity where enabled. Compare narrow and broad scopes against the same batch, not a rule of thumb or a fixed price.
- **Incident record:** log environment, stage, batch ID, expected versus observed counts, query ID, active role and cloud error code. Do not log SAS tokens, presigned URLs or raw order payloads.

Example operator query, from the smoke session; use a role with appropriate query history visibility for cross-session monitoring:

```sql
SELECT query_id, query_tag, role_name, execution_status, error_code,
       total_elapsed_time
FROM TABLE(STAGE_LAB.INFORMATION_SCHEMA.QUERY_HISTORY_BY_SESSION(RESULT_LIMIT => 100))
WHERE query_tag = 'stage_lab:orders_access_smoke'
ORDER BY start_time DESC;
```

`QUERY_HISTORY_BY_SESSION` inspects recent statements from the current session here; the limit is applied before the tag filter. `TOTAL_ELAPSED_TIME` is in milliseconds. Use it for SQL symptoms and timing, not for classifying a missing source batch.

## 7. Lab cleanup and self-check

Only remove objects and grants created exclusively for this lab. Before cleanup, run `SHOW SCHEMAS IN DATABASE STAGE_LAB` and `SHOW OBJECTS IN SCHEMA STAGE_LAB.INGEST` as the lab administrator and review the inventory. If it contains objects from another run or user, do not drop the database. Do not use these examples for a shared production integration or container.

```sql
USE ROLE LAB_STAGE_OWNER;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.ORDERS_CATALOG;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.ORDERS_UPLOAD;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.ORDERS_AZURE;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.ORDERS_S3;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.ORDERS_GCS;
DROP FILE FORMAT STAGE_LAB.INGEST.ORDERS_JSONL_GZ_V1;

USE ROLE ACCOUNTADMIN;
DROP INTEGRATION IF EXISTS LAB_AZURE_ORDERS_INT;
DROP INTEGRATION IF EXISTS LAB_S3_ORDERS_INT;
DROP INTEGRATION IF EXISTS LAB_GCS_ORDERS_INT;

USE ROLE SYSADMIN;
DROP WAREHOUSE LAB_STAGE_WH;
DROP DATABASE STAGE_LAB;

USE ROLE SECURITYADMIN;
DROP ROLE LAB_STAGE_READER;
DROP ROLE LAB_STAGE_OWNER;
```

`IF EXISTS` is used for stage and integration cleanup; it is not evidence that the object ever existed. `DROP DATABASE` removes the disposable database and its schemas. An external stage drop does **not** delete blobs. A dropped named internal stage makes its files unavailable; [recovery via `UNDROP STAGE`](https://docs.snowflake.com/en/sql-reference/sql/undrop-stage) depends on the applicable retention period and the name not already being in use. Dropping a stage is not rolling back rows loaded into a table or revoking cloud IAM.

If a new dedicated Azure assignment was created, revoke it by its exact returned ID:

```bash
az role assignment delete --ids '<lab-role-assignment-resource-id>'
```

Do not delete the Entra enterprise application: other integrations may use it. If you also provisioned the optional private endpoint or additional provider resources, dispose of them only when their owners confirm there are no other consumers. Clean up the actual Azure objects separately using the [Azure lab's cleanup instructions](03_hands_on_azure_blob_delivery.md), after evidence is saved and replay is no longer needed.

**Self-check**

1. Explain why a Snowflake user can query a stage without `USAGE ON INTEGRATION` and why the stage owner cannot lose that grant.
2. Show that the same dataset prefix with and without a trailing slash has different selection semantics. Use isolated synthetic files, not a production container.
3. Demonstrate that `LIST` can see data while `DIRECTORY(@stage)` is empty, and explain why neither proves `VERIFIED`.
4. Decide between a shared integration, separate stage grants, and a separate cloud trust boundary for a partner whose data must be isolated. Prove what the runtime role cannot access.
5. Write a migration acceptance test with positive and negative checks covering network route, file set, parser and rollback, without replacing the live stage.

**Verification scope:** the lab provides observable pass/fail criteria. Live Azure authorization, Snowflake execution and private endpoint provisioning require the reader's own isolated accounts; creating a stage or reviewing its DDL is not a substitute for those checks.

## 8. AWS S3 lab: one raw stage, many datasets

This is a separate end-to-end AWS example. It uses **one new, disposable, general-purpose S3 bucket**, one Snowflake storage integration, one group-level `RAW_S3` stage and two file formats. It does not require the Azure fixture or an Azure account. It reuses the Snowflake-only setup in [§3.2](#32-bootstrap-snowflake-roles-database-and-compute); run that setup first in a disposable Snowflake account and stop if any lab object already exists.

### 8.1 What will be created and who owns what?

```text
AWS account
  S3 bucket: <unique-lab-bucket>        # physical cloud storage
    raw/orders/batch-001/orders.jsonl.gz
    raw/customers/batch-001/customers.csv
    control/...                        # not included in this exercise
  IAM role: snowflake-stage-lab-s3-reader
    permissions: list/read raw/*; no write/delete
    trust: Snowflake IAM user + integration external ID

Snowflake account
  LAB_S3_RAW_INT                       # identity + allowed S3 locations
    STAGE_LAB.INGEST.RAW_S3            # address of bucket/raw/
      /orders/batch-001/               # relative paths, not Snowflake tables
      /customers/batch-001/
    STAGE_LAB.INGEST.AWS_ORDERS_S3     # optional narrow stage
    STAGE_LAB.INGEST.AWS_CUSTOMERS_S3  # optional narrow stage
```

In Snowflake, `raw` here is a **storage prefix**, not a database schema or a table. Files in S3 do not become rows in `RAW_ORDERS_LAB` or `RAW_CUSTOMERS_LAB` just because the stage exists. A stage can be used to address any permitted file beneath its URL, regardless of which table will eventually receive it; the SQL statement selects the table.

**Prerequisites and safety**

- AWS CLI configured with a lab identity authorized to create a bucket, upload the lab files, and manage the lab IAM role. Snowflake CLI or another supported SQL client and an existing Snowflake user are required. Replace every `<...>` placeholder with your own value.
- Use a new globally unique bucket and lab-only AWS account or approved isolated environment. The example uses commercial AWS and `us-east-1`; use your approved region and its matching bucket creation syntax if different. AWS requests, S3 storage, data transfer and Snowflake compute can incur costs.
- No production data. Do not attach this bucket to Snowpipe or another automatic consumer. The fixture proves access and parsing; it does **not** implement a manifest, independent verifier, or a production delivery protocol.
- S3 Block Public Access must remain enabled. This example assumes SSE-S3 for the fixture. A bucket policy, organization policy, VPC endpoint policy, explicit deny or KMS key policy may require additional review; do not make a bucket public to fix a `403`.

### 8.2 Create the storage and publish sample data

Run on the administrator's machine, after choosing a **new** bucket name. The publisher identity is the CLI identity below; the Snowflake IAM role created later is a different, read-only consumer.

```bash
export AWS_REGION='us-east-1'
export LAB_BUCKET='<globally-unique-new-lab-bucket>'
export AWS_PROFILE='<approved-lab-profile>'

aws sts get-caller-identity --profile "$AWS_PROFILE"
aws s3api create-bucket \
  --bucket "$LAB_BUCKET" --region "$AWS_REGION" --profile "$AWS_PROFILE"
aws s3api put-public-access-block \
  --bucket "$LAB_BUCKET" --profile "$AWS_PROFILE" \
  --public-access-block-configuration \
  'BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true'
aws s3api get-public-access-block \
  --bucket "$LAB_BUCKET" --profile "$AWS_PROFILE"
```

Confirm the caller account and successful bucket creation **before** proceeding; if the name exists or creation fails, stop and choose another name. For `us-east-1`, omit `--create-bucket-configuration`; for another commercial region supply the correct `LocationConstraint` as documented by [AWS](https://docs.aws.amazon.com/cli/latest/reference/s3api/create-bucket.html). `put-public-access-block` modifies the bucket configuration, so never point it at a shared bucket without approval.

In a new empty local directory:

```bash
python3 - <<'PY'
import csv
import gzip
import json
from pathlib import Path

orders = [
    {"order_id": "O-001", "customer_id": "C-001", "amount_cents": 1250},
    {"order_id": "O-002", "customer_id": "C-002", "amount_cents": 1875},
    {"order_id": "O-003", "customer_id": "C-001", "amount_cents": 900},
]
with gzip.open("orders.jsonl.gz", "xt", encoding="utf-8", newline="\n") as out:
    for row in orders:
        out.write(json.dumps(row, separators=(",", ":")) + "\n")
with Path("customers.csv").open("w", encoding="utf-8", newline="") as out:
    writer = csv.writer(out, lineterminator="\n")
    writer.writerow(["customer_id", "customer_name"])
    writer.writerows([["C-001", "Ada"], ["C-002", "Lin"]])
PY

aws s3 cp orders.jsonl.gz "s3://${LAB_BUCKET}/raw/orders/batch-001/orders.jsonl.gz" \
  --sse AES256 --region "$AWS_REGION" --profile "$AWS_PROFILE"
aws s3 cp customers.csv "s3://${LAB_BUCKET}/raw/customers/batch-001/customers.csv" \
  --sse AES256 --region "$AWS_REGION" --profile "$AWS_PROFILE"
aws s3api list-objects-v2 --bucket "$LAB_BUCKET" --prefix 'raw/' \
  --region "$AWS_REGION" --profile "$AWS_PROFILE"
```

The two `cp` commands write exactly the keys in the diagram; check both exit statuses and the returned listing. `--sse AES256` requests S3-managed server-side encryption, not a client-side file encryption key. In real ingestion use a unique batch/run ID and no-overwrite publication controls. These sample commands are **not** a safe retry protocol: reusing the keys could replace objects. The publisher needs write permissions; do not copy those permissions to the Snowflake reader.

### 8.3 Create an AWS read policy and IAM role

In the AWS console, create the IAM role `snowflake-stage-lab-s3-reader` as an **AWS account / another AWS account** role, initially using your own AWS account ID and requiring a temporary external ID, as described in [Snowflake's setup steps](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration#step-2-create-the-iam-role-in-aws). This is only a bootstrap trust: use an isolated account, do not give other principals permission to assume it, and replace that trust immediately in §8.4. The role ARN is `arn:aws:iam::<aws-account-id>:role/snowflake-stage-lab-s3-reader`. If it already exists, stop instead of changing a shared role.

Attach the following **inline permission policy** to that lab role in IAM after replacing `<bucket>` with the new bucket name:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LocateBucket",
      "Effect": "Allow",
      "Action": "s3:GetBucketLocation",
      "Resource": "arn:aws:s3:::<bucket>"
    },
    {
      "Sid": "ListRawPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<bucket>",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["raw/", "raw/*"]
        }
      }
    },
    {
      "Sid": "ReadRawObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::<bucket>/raw/*"
    }
  ]
}
```

Bucket-level `GetBucketLocation` has no prefix condition; `ListBucket` uses the requested `s3:prefix`; object-level read uses object ARNs. The list condition includes the exact `raw/` prefix and descendants so both group-stage and dataset-prefix listing are permitted. It does not allow listing the bucket root. There is deliberately no `PutObject` or `DeleteObject`: `COPY` with purge, unload and `REMOVE` are not part of this design. Version reads are included for Snowflake's documented read permission set; the lab does not itself pin a version. Record the inline policy name for teardown.

This policy is not the role trust policy. A permissions policy says **what the assumed role may do**; trust says **who can assume it**. Bucket policies, permission boundaries, SCPs and explicit denies can further restrict effective access. If the bucket requires SSE-KMS, separately authorize the role to use the applicable key, and test the actual read; `ListBucket` alone cannot validate KMS.

### 8.4 Create the integration and complete AWS trust

In Snowflake, as the integration administrator:

```sql
USE ROLE ACCOUNTADMIN;
CREATE STORAGE INTEGRATION LAB_S3_RAW_INT
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::<aws-account-id>:role/snowflake-stage-lab-s3-reader'
  STORAGE_ALLOWED_LOCATIONS = ('s3://<bucket>/raw/')
  COMMENT = 'Lab: shared raw prefix for orders and customers';

DESC STORAGE INTEGRATION LAB_S3_RAW_INT;
GRANT USAGE ON INTEGRATION LAB_S3_RAW_INT TO ROLE LAB_STAGE_OWNER;
```

Record `STORAGE_AWS_IAM_USER_ARN` and `STORAGE_AWS_EXTERNAL_ID` from the `DESC` result. In AWS IAM, edit the new role's **trust relationship** to the following, substituting those exact values:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustThisSnowflakeIntegration",
      "Effect": "Allow",
      "Principal": {
        "AWS": "<STORAGE_AWS_IAM_USER_ARN>"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "<STORAGE_AWS_EXTERNAL_ID>"
        }
      }
    }
  ]
}
```

Save and review the **actual trust policy**; ensure the temporary bootstrap principal is gone. Snowflake uses one S3 IAM user per Snowflake account for S3 integrations, while the assumed IAM role and external ID govern the trust in this integration. The external ID is a confused-deputy protection, not an AWS access key. Do not paste credentials into SQL or commit environment-specific policies with secrets.

```sql
SELECT SYSTEM$VALIDATE_STORAGE_INTEGRATION(
  'LAB_S3_RAW_INT', 's3://<bucket>/raw/', 'unused-for-list.txt', 'list'
);
```

Expect JSON `status: success`. A successful `list` tests that operation, not object decryption or data completeness. Allow for IAM propagation. If it fails, check the exact trust principal and external ID, role ARN, IAM policy, S3 bucket policy and network restrictions; do not use `all` because it also attempts write and delete.

### 8.5 Create one raw stage for both data sets

The owner and reader roles, namespace grants and warehouse come from §3.2. Create new file formats for this AWS lab:

```sql
USE ROLE LAB_STAGE_OWNER;
USE SECONDARY ROLES NONE;

CREATE FILE FORMAT STAGE_LAB.INGEST.AWS_JSON_GZIP_V1
  TYPE = JSON COMPRESSION = GZIP MULTI_LINE = FALSE;
CREATE FILE FORMAT STAGE_LAB.INGEST.AWS_CUSTOMER_CSV_V1
  TYPE = CSV COMPRESSION = NONE SKIP_HEADER = 1;

CREATE STAGE STAGE_LAB.INGEST.RAW_S3
  URL = 's3://<bucket>/raw/'
  STORAGE_INTEGRATION = LAB_S3_RAW_INT
  DIRECTORY = (ENABLE = FALSE)
  COMMENT = 'Lab group stage: raw orders and customers';

GRANT USAGE ON STAGE STAGE_LAB.INGEST.RAW_S3 TO ROLE LAB_STAGE_READER;
GRANT USAGE ON FILE FORMAT STAGE_LAB.INGEST.AWS_JSON_GZIP_V1 TO ROLE LAB_STAGE_READER;
GRANT USAGE ON FILE FORMAT STAGE_LAB.INGEST.AWS_CUSTOMER_CSV_V1 TO ROLE LAB_STAGE_READER;
```

There is **no integration per table**: this integration authorizes creation of stages within `raw/` and supplies the AWS role. The stage is also not a table; it is a shared address to `raw/`. The AWS policy in §8.3 bounds what the role can actually read. Without an explicit stage format Snowflake defaults to CSV, so these mixed-format queries **must** choose the corresponding format.

```sql
USE ROLE LAB_STAGE_READER;
USE SECONDARY ROLES NONE;
USE WAREHOUSE LAB_STAGE_WH;

LIST @STAGE_LAB.INGEST.RAW_S3/orders/batch-001/;
LIST @STAGE_LAB.INGEST.RAW_S3/customers/batch-001/;

SELECT METADATA$FILENAME AS source_file,
       f.$1:order_id::STRING AS order_id,
       f.$1:customer_id::STRING AS customer_id,
       f.$1:amount_cents::INTEGER AS amount_cents
FROM @STAGE_LAB.INGEST.RAW_S3/orders/batch-001/
  (FILE_FORMAT => 'STAGE_LAB.INGEST.AWS_JSON_GZIP_V1',
   PATTERN => '.*orders[.]jsonl[.]gz$') f
ORDER BY order_id;

SELECT METADATA$FILENAME AS source_file,
       f.$1::STRING AS customer_id,
       f.$2::STRING AS customer_name
FROM @STAGE_LAB.INGEST.RAW_S3/customers/batch-001/
  (FILE_FORMAT => 'STAGE_LAB.INGEST.AWS_CUSTOMER_CSV_V1',
   PATTERN => '.*customers[.]csv$') f
ORDER BY customer_id;
```

Expect **one file and three orders** in the first path, **one file and two customers** in the second. `METADATA$FILENAME` shows where a row came from. A successful `SELECT` is not a loaded table and does not verify a batch manifest.

**Bad:** `SELECT ... FROM @RAW_S3/` without a scoped path and explicit format. The default CSV parser may fail on gzip JSON or return misleading columns, and the query addresses files unrelated to the requested dataset. **Good:** target a dataset/batch prefix with its contract-specific format. **Trade-off:** more configuration per dataset; in exchange each pipeline is explicit about its parser and blast radius.

### 8.6 Optional: load two disposable raw tables from the same stage

This small bridge demonstrates the relationship, not a production loading recipe. Only run it in the new lab database with the synthetic fixture. There is no verifier or ledger here, so the example does **not** demonstrate a production `VERIFIED` gate. For a real batch, verify the manifest first, map its exact keys to stage-relative paths, then reconcile each load.

```sql
USE ROLE SYSADMIN;
GRANT CREATE TABLE ON SCHEMA STAGE_LAB.INGEST TO ROLE LAB_STAGE_OWNER;
GRANT USAGE ON WAREHOUSE LAB_STAGE_WH TO ROLE LAB_STAGE_OWNER;

USE ROLE LAB_STAGE_OWNER;
USE WAREHOUSE LAB_STAGE_WH;
CREATE TABLE STAGE_LAB.INGEST.RAW_ORDERS_LAB (PAYLOAD VARIANT);
CREATE TABLE STAGE_LAB.INGEST.RAW_CUSTOMERS_LAB (
  CUSTOMER_ID STRING,
  CUSTOMER_NAME STRING
);

COPY INTO STAGE_LAB.INGEST.RAW_ORDERS_LAB
  FROM @STAGE_LAB.INGEST.RAW_S3
  FILES = ('orders/batch-001/orders.jsonl.gz')
  FILE_FORMAT = (FORMAT_NAME = 'STAGE_LAB.INGEST.AWS_JSON_GZIP_V1')
  ON_ERROR = ABORT_STATEMENT;

COPY INTO STAGE_LAB.INGEST.RAW_CUSTOMERS_LAB
  FROM @STAGE_LAB.INGEST.RAW_S3
  FILES = ('customers/batch-001/customers.csv')
  FILE_FORMAT = (FORMAT_NAME = 'STAGE_LAB.INGEST.AWS_CUSTOMER_CSV_V1')
  ON_ERROR = ABORT_STATEMENT;

SELECT COUNT(*) AS order_rows FROM STAGE_LAB.INGEST.RAW_ORDERS_LAB;
SELECT COUNT(*) AS customer_rows FROM STAGE_LAB.INGEST.RAW_CUSTOMERS_LAB;
```

`FILES` names are relative to the stage's `raw/` URL. The first table has one `VARIANT` column for the JSON document; CSV field order matches the two columns in the second. `ON_ERROR = ABORT_STATEMENT` fails the individual `COPY` on an error; it does **not** create an atomic transaction across the two separate statements. Inspect both per-file `COPY` results as well as counts: expect 3 and 2. A later rerun may skip already loaded files due to Snowflake's load history; it is not proof of an exactly-once business outcome. Do not use `FORCE = TRUE` to make the lab appear successful.

### 8.7 One integration, many stages: restrict readers by dataset

The shared stage grant exposes **both** prefixes through `RAW_S3`. A prefix in a query is a selection, not an authorization boundary. If the orders reader must not read customers, do not grant it `USAGE` on the broad stage. Instead, the same integration can back separate stages:

```sql
USE ROLE SECURITYADMIN;
CREATE ROLE LAB_ORDERS_ONLY;
CREATE ROLE LAB_CUSTOMERS_ONLY;
GRANT ROLE LAB_ORDERS_ONLY TO ROLE SYSADMIN;
GRANT ROLE LAB_CUSTOMERS_ONLY TO ROLE SYSADMIN;
GRANT ROLE LAB_ORDERS_ONLY TO USER <lab_user>;
GRANT ROLE LAB_CUSTOMERS_ONLY TO USER <lab_user>;

USE ROLE SYSADMIN;
GRANT USAGE ON DATABASE STAGE_LAB TO ROLE LAB_ORDERS_ONLY;
GRANT USAGE ON DATABASE STAGE_LAB TO ROLE LAB_CUSTOMERS_ONLY;
GRANT USAGE ON SCHEMA STAGE_LAB.INGEST TO ROLE LAB_ORDERS_ONLY;
GRANT USAGE ON SCHEMA STAGE_LAB.INGEST TO ROLE LAB_CUSTOMERS_ONLY;
GRANT USAGE ON WAREHOUSE LAB_STAGE_WH TO ROLE LAB_ORDERS_ONLY;
GRANT USAGE ON WAREHOUSE LAB_STAGE_WH TO ROLE LAB_CUSTOMERS_ONLY;

USE ROLE LAB_STAGE_OWNER;
CREATE STAGE STAGE_LAB.INGEST.AWS_ORDERS_S3
  URL = 's3://<bucket>/raw/orders/'
  STORAGE_INTEGRATION = LAB_S3_RAW_INT;
CREATE STAGE STAGE_LAB.INGEST.AWS_CUSTOMERS_S3
  URL = 's3://<bucket>/raw/customers/'
  STORAGE_INTEGRATION = LAB_S3_RAW_INT;
GRANT USAGE ON STAGE STAGE_LAB.INGEST.AWS_ORDERS_S3 TO ROLE LAB_ORDERS_ONLY;
GRANT USAGE ON STAGE STAGE_LAB.INGEST.AWS_CUSTOMERS_S3 TO ROLE LAB_CUSTOMERS_ONLY;
GRANT USAGE ON FILE FORMAT STAGE_LAB.INGEST.AWS_JSON_GZIP_V1 TO ROLE LAB_ORDERS_ONLY;
GRANT USAGE ON FILE FORMAT STAGE_LAB.INGEST.AWS_CUSTOMER_CSV_V1 TO ROLE LAB_CUSTOMERS_ONLY;
```

```sql
USE ROLE LAB_ORDERS_ONLY;
USE SECONDARY ROLES NONE;
USE WAREHOUSE LAB_STAGE_WH;
LIST @STAGE_LAB.INGEST.AWS_ORDERS_S3/batch-001/;

SELECT f.$1:order_id::STRING AS order_id
FROM @STAGE_LAB.INGEST.AWS_ORDERS_S3/batch-001/
  (FILE_FORMAT => 'STAGE_LAB.INGEST.AWS_JSON_GZIP_V1') f
ORDER BY order_id;

-- Run separately: each must fail with an authorization error.
LIST @STAGE_LAB.INGEST.AWS_CUSTOMERS_S3/batch-001/;
LIST @STAGE_LAB.INGEST.RAW_S3/customers/batch-001/;
```

The positive query returns three order IDs. Test `LAB_CUSTOMERS_ONLY` symmetrically: list and query its stage with the CSV format; attempts to use `RAW_S3` or `AWS_ORDERS_S3` should fail. Verify no inherited role or `PUBLIC` grant supplies access. Do not grant the restricted roles `USAGE` on `LAB_S3_RAW_INT`: together with `CREATE STAGE` it can allow creating another stage within the allowlist, and integration usage can also permit direct external-location `COPY` without a named stage when the role has suitable table privileges. The shared AWS role can still read both datasets. For cloud-level isolation, use separate IAM roles and integration trust/scopes, and test each role's actual effective access; separate Snowflake stages alone do not provide that isolation.

**Choice:** a shared group stage makes onboarding and a common ingestion service simpler, but every grantee can address the entire group and a bad root scan has a larger blast radius. Narrow stages with shared integration improve Snowflake RBAC without multiplying cloud credentials; their cloud role remains shared. Separate integrations with separate AWS roles add stronger independent cloud permissions and revocation, at the cost of more IAM and operational ownership.

### 8.8 One integration with several non-adjacent locations

An integration is not limited to one table or one bucket. For example, an administrator could create the following **alternative**, after separately granting its IAM role read/list access to both S3 locations and configuring trust:

```sql
CREATE STORAGE INTEGRATION PROD_S3_MULTI_INT
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::<aws-account-id>:role/<reviewed-multi-prefix-role>'
  STORAGE_ALLOWED_LOCATIONS = (
    's3://<sales-bucket>/landing/orders/',
    's3://<crm-bucket>/landing/customers/'
  );
```

Then create `ORDERS_STAGE` at the first URL and `CUSTOMERS_STAGE` at the second, both using `PROD_S3_MULTI_INT`, and grant each to its appropriate runtime role. The integration does not itself create stages or grant AWS access. The role policy and any bucket/KMS policies must allow **both** locations. With only these two allowed locations, a single stage at `s3://<sales-bucket>/landing/` is not allowed: the broader parent must itself be allowed, which also widens the possible stage scope. Avoid `('*')` as an easy fix.

Azure uses the same multiple-location shape, for example:

```sql
CREATE STORAGE INTEGRATION PROD_AZURE_MULTI_INT
  TYPE = EXTERNAL_STAGE STORAGE_PROVIDER = 'AZURE' ENABLED = TRUE
  AZURE_TENANT_ID = '<tenant-id>'
  STORAGE_ALLOWED_LOCATIONS = (
    'azure://<account>.blob.core.windows.net/<container>/landing/orders/',
    'azure://<account>.blob.core.windows.net/<container>/landing/customers/'
  );
```

It still requires the Azure consent and reader role assignment described in §3.3, and locations must be in the integration's tenant. Both snippets are architecture examples, not additional commands required by the AWS lab.

### 8.9 AWS cleanup

Only remove the dedicated resources created by this lab. Do not run §7's database cleanup until you have removed the additional AWS lab objects and confirmed no other user or exercise needs the database.

```sql
USE ROLE LAB_STAGE_OWNER;
DROP TABLE IF EXISTS STAGE_LAB.INGEST.RAW_ORDERS_LAB;
DROP TABLE IF EXISTS STAGE_LAB.INGEST.RAW_CUSTOMERS_LAB;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.AWS_ORDERS_S3;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.AWS_CUSTOMERS_S3;
DROP STAGE IF EXISTS STAGE_LAB.INGEST.RAW_S3;
DROP FILE FORMAT IF EXISTS STAGE_LAB.INGEST.AWS_JSON_GZIP_V1;
DROP FILE FORMAT IF EXISTS STAGE_LAB.INGEST.AWS_CUSTOMER_CSV_V1;
USE ROLE ACCOUNTADMIN;
DROP INTEGRATION IF EXISTS LAB_S3_RAW_INT;
USE ROLE SECURITYADMIN;
DROP ROLE IF EXISTS LAB_ORDERS_ONLY;
DROP ROLE IF EXISTS LAB_CUSTOMERS_ONLY;
```

Review the two exact S3 keys and bucket identity first; then the publisher/admin can delete only the sample objects:

```bash
aws s3 rm "s3://${LAB_BUCKET}/raw/orders/batch-001/orders.jsonl.gz" \
  --region "$AWS_REGION" --profile "$AWS_PROFILE"
aws s3 rm "s3://${LAB_BUCKET}/raw/customers/batch-001/customers.csv" \
  --region "$AWS_REGION" --profile "$AWS_PROFILE"
```

An AWS administrator should remove the lab role's inline policy and then delete that **dedicated** IAM role. Review the bucket for other objects, object versions and delete markers before deleting it in the console; if any are not from this lab, stop. A deleted versioned object can leave previous versions behind. Remove only the two local fixture files from the scratch directory when no longer needed. If you also created the Snowflake objects from §3.2, complete the reviewed cleanup in §7. Never delete Snowflake's shared AWS IAM user.

## 9. Internal storage for a group of datasets

An internal stage is Snowflake-managed storage, not a pointer to the S3 bucket above. You do **not** create a storage integration, IAM role or S3 bucket for `CREATE STAGE` without `URL`. Snowflake's named internal stage can be shared across tables and users with stage-level grants.

Use the local `orders.jsonl.gz` and `customers.csv` from §8.2; to run only this internal-stage exercise, execute **only the Python fixture-generation part** of that section, not the AWS commands. No AWS account or CLI is needed. Run `PUT` from a supported client on the machine that has those files. Run §3.2's Snowflake bootstrap and create `AWS_JSON_GZIP_V1` / `AWS_CUSTOMER_CSV_V1` from §8.5 first if not already present; those file formats are ordinary Snowflake objects despite their lab names. Replace `<absolute-directory>` without its initial `/`; use an absolute path that does not contain spaces for this exercise.

```sql
USE ROLE LAB_STAGE_OWNER;
CREATE STAGE STAGE_LAB.INGEST.RAW_INTERNAL
  ENCRYPTION = (TYPE = 'SNOWFLAKE_FULL')
  COMMENT = 'Lab group upload: orders and customers';
GRANT READ ON STAGE STAGE_LAB.INGEST.RAW_INTERNAL TO ROLE LAB_STAGE_READER;

PUT file:///<absolute-directory>/orders.jsonl.gz
  @STAGE_LAB.INGEST.RAW_INTERNAL/orders/batch-001/
  AUTO_COMPRESS = FALSE SOURCE_COMPRESSION = GZIP OVERWRITE = FALSE;
PUT file:///<absolute-directory>/customers.csv
  @STAGE_LAB.INGEST.RAW_INTERNAL/customers/batch-001/
  AUTO_COMPRESS = FALSE SOURCE_COMPRESSION = NONE OVERWRITE = FALSE;
```

`SOURCE_COMPRESSION` describes the existing source bytes; `AUTO_COMPRESS = FALSE` preserves those formats, so the JSON remains gzip and the CSV remains uncompressed. Inspect each `PUT` result for uploaded versus skipped or failed files. `OVERWRITE = FALSE` is not a substitute for unique immutable batch names or a verifier. A separate uploader needs `READ` and `WRITE` on the internal stage; the reader receives `READ` only.

```sql
USE ROLE LAB_STAGE_READER;
USE SECONDARY ROLES NONE;
USE WAREHOUSE LAB_STAGE_WH;
LIST @STAGE_LAB.INGEST.RAW_INTERNAL/orders/batch-001/;
LIST @STAGE_LAB.INGEST.RAW_INTERNAL/customers/batch-001/;

SELECT f.$1:order_id::STRING AS order_id
FROM @STAGE_LAB.INGEST.RAW_INTERNAL/orders/batch-001/
  (FILE_FORMAT => 'STAGE_LAB.INGEST.AWS_JSON_GZIP_V1') f
ORDER BY order_id;

SELECT f.$1::STRING AS customer_id, f.$2::STRING AS customer_name
FROM @STAGE_LAB.INGEST.RAW_INTERNAL/customers/batch-001/
  (FILE_FORMAT => 'STAGE_LAB.INGEST.AWS_CUSTOMER_CSV_V1') f
ORDER BY customer_id;
```

Expect the same **three orders and two customers** as the S3 lab. The optional two-table `COPY` in §8.6 also applies to an internal stage: replace the source stage with `RAW_INTERNAL` while keeping the same relative `FILES` paths and explicit formats. Use new empty destination tables or independently reconcile existing load history.

**Isolation:** `READ` on a named internal stage applies to the stage, not just one of these prefixes. For dataset-specific permissions, create **separate internal stages** and grant each to its own role; paths within `RAW_INTERNAL` are organization, not independent grants. If the requirements are durable cross-platform delivery, external replay and other consumers, an external landing zone can be a better fit than maintaining a second file copy in Snowflake. Conversely, a small controlled client upload can avoid cloud IAM and bucket management entirely.

**Cleanup:** as `LAB_STAGE_OWNER`, run `DROP STAGE STAGE_LAB.INGEST.RAW_INTERNAL` only after confirming its files are no longer needed. Do this before dropping the shared formats and database in §8.9 / §7. Internal-stage files become unavailable on drop and are recoverable only within the configured stage retention window; keep an independent copy if replay matters.

## References

- DDL: [CREATE STAGE](https://docs.snowflake.com/en/sql-reference/sql/create-stage), [ALTER STAGE](https://docs.snowflake.com/en/sql-reference/sql/alter-stage), [CREATE STORAGE INTEGRATION](https://docs.snowflake.com/en/sql-reference/sql/create-storage-integration), [DROP STAGE](https://docs.snowflake.com/en/sql-reference/sql/drop-stage), [UNDROP STAGE](https://docs.snowflake.com/en/sql-reference/sql/undrop-stage).
- Access: [Configure Azure storage](https://docs.snowflake.com/en/user-guide/data-load-azure-config), [Azure private connectivity](https://docs.snowflake.com/en/user-guide/data-load-azure-private), [stage privileges](https://docs.snowflake.com/en/user-guide/security-access-control-privileges#label-access-control-privileges-stage), [integration validation](https://docs.snowflake.com/en/sql-reference/functions/system_validate_storage_integration).
- Operations: [LIST](https://docs.snowflake.com/en/sql-reference/sql/list), [query staged files](https://docs.snowflake.com/en/user-guide/querying-stage), [file metadata](https://docs.snowflake.com/en/user-guide/querying-metadata), [directory tables](https://docs.snowflake.com/en/user-guide/data-load-dirtables), [PUT](https://docs.snowflake.com/en/sql-reference/sql/put), [GET](https://docs.snowflake.com/en/sql-reference/sql/get), [REMOVE](https://docs.snowflake.com/en/sql-reference/sql/remove).
