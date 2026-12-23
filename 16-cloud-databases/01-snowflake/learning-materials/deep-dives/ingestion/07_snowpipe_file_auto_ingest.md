# Snowpipe: automated file ingestion on Azure and AWS

**Audience:** data engineers through architects. **Prerequisites:** [verified object delivery](01_files_in_object_storage.md), [Stage and storage integration](04_stage_and_storage_integration.md), [file-format contracts](05_file_formats_and_parsing.md), and [`COPY INTO` batch loading](06_copy_into_batch_loading.md). **Outcome:** configure cloud notifications that automatically make newly finalized objects available to Snowpipe, create one pipe per dataset/table, and operate partial arrivals, errors, missed events and backfills.

Snowpipe is **automated file loading**. It does not verify a multi-file batch, create a target table, or turn a notification into a source completeness guarantee. For row-oriented low-latency writes, see [Snowpipe Streaming: direct SDK ingestion, Kafka, and production recovery](08_snowpipe_streaming.md); it uses a different ingestion API and architecture.

## 1. Production model: object event → queue → pipe

```mermaid
flowchart LR
    P[Producer finalizes object] --> B[(Azure Blob / S3)]
    B --> N[Event Grid / S3 event notification]
    N --> Q[Azure Storage Queue / Snowflake-managed SQS]
    Q -->|notification integration or pipe queue| PI[Snowflake pipe]
    PI -->|fixed COPY statement| RAW[(Dataset raw table)]
    B --> V[Independent batch verifier]
    V --> L[(Delivery ledger: VERIFIED)]
    RAW --> R[Reconciliation task / orchestrator]
    L --> R
    R -->|all files and rows reconcile| D[Release to downstream]
```

For a three-file orders delivery, Snowpipe can load partition 0 as soon as its finalized object event arrives, while partitions 1 and 2 are still missing. That is normal **per-file** loading. To keep partial data out of downstream views, publish only batches whose verifier status is `VERIFIED` **and** whose Snowflake load results reconcile to all expected keys and rows.

| Component | Owns | Does not own |
| --- | --- | --- |
| Producer and cloud store | Final object bytes and object-created event | Source completeness |
| Cloud notification service | Deliver object-created event to queue | Delivery manifest validation |
| Stage integration | Read access to cloud object | Notification queue access |
| Notification integration / SQS subscription | Snowflake's access to event queue | File parsing or target table |
| Pipe | Durable Snowflake `COPY` definition and per-file ingest queue/history | Multi-file atomicity or arbitrary per-event business logic |
| Verifier/reconciler | Manifest/source completeness and load-to-manifest reconciliation | Snowflake cloud event transport |
| dbt or consumers | Standardization and business rules | Detecting an entirely missing expected delivery without an independent schedule/ledger |

## 2. Architecture choices before creating pipes

| Requirement | Recommendation | Reason / trade-off |
| --- | --- | --- |
| Raw can accept each finalized file independently | One pipe per dataset/table and non-overlapping path | Low-latency arrival; raw may be partial until the slowest file arrives |
| No raw row before whole batch is complete | `COPY INTO` after verifier marks a batch `VERIFIED` | Snowpipe does not have a manifest gate in its pipe `COPY` statement |
| Several datasets share a bucket/container | One integration and optionally group stage; separate pipe and target per dataset | Reuses access setup while preserving parser and file-route boundaries |
| Same event must feed multiple subscribers | S3 SNS/EventBridge fan-out or separate Azure Event Grid subscriptions/queues | Cloud event destinations have overlap/ownership rules; avoid two consumers stealing from the same queue |
| Need deterministic replay/backfill | Immutable object keys + delivery/load ledgers + controlled `COPY INTO` backfill | Pipe metadata is finite and a forced reload can duplicate records |
| Low latency below file micro-batches | Compare Snowpipe Streaming | Removes object/event/file overhead but changes client, checkpoint and operations design |

**Do not** point two pipes at overlapping paths unless duplicate loading is intended and explicitly deduplicated. Each pipe independently matches its own location and can load a matching file into its own target. A group stage is a shared address; the pipe's `FROM @stage/<path>` determines its input.

## 3. Snowflake objects shared by Azure and AWS

The stages and named formats should already exist from the [Stage guide](04_stage_and_storage_integration.md) and [File Format guide](05_file_formats_and_parsing.md). This section creates target tables, ownership roles, and pipes. Run as an administrator in a **disposable** lab account and substitute the environment-specific names.

### 3.1 Create raw targets and owner roles

Create constraints and error logging before a pipe if the source contract requires them. Snowpipe has constraints on changing check constraints after a pipe uses a target.

```sql
USE ROLE SYSADMIN;

CREATE TABLE IF NOT EXISTS INGEST_DB.RAW.RAW_ORDERS_PIPE (
  PAYLOAD VARIANT,
  SOURCE_FILE VARCHAR,
  BATCH_ID VARCHAR
) ERROR_LOGGING = TRUE;
CREATE TABLE IF NOT EXISTS INGEST_DB.RAW.RAW_CUSTOMERS_PIPE (
  CUSTOMER_ID VARCHAR,
  CUSTOMER_NAME VARCHAR,
  SOURCE_FILE VARCHAR,
  BATCH_ID VARCHAR
);

USE ROLE SECURITYADMIN;
CREATE ROLE IF NOT EXISTS ORDERS_PIPE_OWNER;
CREATE ROLE IF NOT EXISTS CUSTOMERS_PIPE_OWNER;
GRANT ROLE ORDERS_PIPE_OWNER TO ROLE SYSADMIN;
GRANT ROLE CUSTOMERS_PIPE_OWNER TO ROLE SYSADMIN;

GRANT USAGE ON DATABASE INGEST_DB TO ROLE ORDERS_PIPE_OWNER;
GRANT USAGE ON SCHEMA INGEST_DB.RAW TO ROLE ORDERS_PIPE_OWNER;
GRANT CREATE PIPE ON SCHEMA INGEST_DB.RAW TO ROLE ORDERS_PIPE_OWNER;
GRANT INSERT ON TABLE INGEST_DB.RAW.RAW_ORDERS_PIPE TO ROLE ORDERS_PIPE_OWNER;
GRANT USAGE ON STAGE INGEST_DB.RAW.RAW_S3 TO ROLE ORDERS_PIPE_OWNER;
GRANT USAGE ON FILE FORMAT INGEST_DB.RAW.ORDERS_JSONL_GZ_V1 TO ROLE ORDERS_PIPE_OWNER;

GRANT USAGE ON DATABASE INGEST_DB TO ROLE CUSTOMERS_PIPE_OWNER;
GRANT USAGE ON SCHEMA INGEST_DB.RAW TO ROLE CUSTOMERS_PIPE_OWNER;
GRANT CREATE PIPE ON SCHEMA INGEST_DB.RAW TO ROLE CUSTOMERS_PIPE_OWNER;
GRANT INSERT ON TABLE INGEST_DB.RAW.RAW_CUSTOMERS_PIPE TO ROLE CUSTOMERS_PIPE_OWNER;
GRANT USAGE ON STAGE INGEST_DB.RAW.RAW_S3 TO ROLE CUSTOMERS_PIPE_OWNER;
GRANT USAGE ON FILE FORMAT INGEST_DB.RAW.CUSTOMERS_CSV_V1 TO ROLE CUSTOMERS_PIPE_OWNER;
```

`ERROR_LOGGING = TRUE` is enabled for the orders target before its pipe is created so supported rejected JSON records can be inspected in `ERROR_TABLE`. If this table already exists, enable it once as an administrator before deploying the pipe:

```sql
ALTER TABLE INGEST_DB.RAW.RAW_ORDERS_PIPE SET ERROR_LOGGING = TRUE;
```

For an existing pipe, Snowflake can take up to 15 minutes to begin recording errors after this change. Error logging also changes handling of supported DML errors on the target. The error table can contain rejected source records, including sensitive values; restrict access and retention.

In production separate deployment/ownership identities from human operators. The pipe runs using privileges of its **owner**. Give each owner only the stage, format, target, and notification integration needed for its pipe; don't use `ACCOUNTADMIN` as the routine pipe owner.

The examples include `METADATA$FILENAME` and a batch ID derived from the stage-relative layout `dataset/<batch_id>/...`. This is required for a downstream release view to associate raw rows with `BATCH_RELEASE`. Validate `METADATA$FILENAME` normalization against the verifier's keys in your account. The AWS and Azure definitions below are **alternative deployments**; do not run both providers into the same target for the same feed unless you have an explicit cross-source deduplication contract.

If the target has `ERROR_LOGGING = TRUE`, error tables contain rejected source values and must be treated as sensitive. Enable the property deliberately, review access/retention, and understand that error logging also changes how supported DML errors on that table behave. See [Snowflake error logging](https://docs.snowflake.com/en/user-guide/data-load-error-tables).

## 4. AWS S3: automatically load each new file

### 4.1 Trust and storage stage

Use the [S3 storage integration and stage from the AWS Stage lab](04_stage_and_storage_integration.md#8-aws-s3-lab-one-raw-stage-many-datasets). Recheck these before using Snowpipe:

- Integration role has S3 `ListBucket`/`GetObject` at the intended prefix and can decrypt the selected SSE-KMS objects when applicable.
- Stage URL is exactly `s3://<bucket>/raw/` with trailing slash.
- `DESC STAGE` and `LIST @stage/orders/` succeed under the relevant role.
- File formats match the producer.

Snowpipe needs a **separate cloud notification path**. The S3 storage integration used to read bytes does not configure S3 events.

### 4.2 Create order and customer pipes against disjoint prefixes

The simplest S3 setup uses the Snowflake-managed SQS queue. Create each pipe, then inspect its notification channel. Snowflake commonly reuses a queue for pipes in the same Snowflake account and AWS region; **always inspect `DESC PIPE` output for each pipe** rather than assuming the ARN.

```sql
USE ROLE ORDERS_PIPE_OWNER;
CREATE PIPE INGEST_DB.RAW.ORDERS_S3_PIPE
  AUTO_INGEST = TRUE
  COMMENT = 'S3 raw orders; files arrive independently; batch verifier gates downstream'
AS
  COPY INTO INGEST_DB.RAW.RAW_ORDERS_PIPE (PAYLOAD, SOURCE_FILE, BATCH_ID)
  FROM (
    SELECT $1, METADATA$FILENAME, SPLIT_PART(METADATA$FILENAME, '/', 2)
    FROM @INGEST_DB.RAW.RAW_S3/orders/
  )
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1')
  ON_ERROR = CONTINUE;

DESC PIPE INGEST_DB.RAW.ORDERS_S3_PIPE;

USE ROLE CUSTOMERS_PIPE_OWNER;
CREATE PIPE INGEST_DB.RAW.CUSTOMERS_S3_PIPE
  AUTO_INGEST = TRUE
  COMMENT = 'S3 raw customers; disjoint prefix and table'
AS
  COPY INTO INGEST_DB.RAW.RAW_CUSTOMERS_PIPE
    (CUSTOMER_ID, CUSTOMER_NAME, SOURCE_FILE, BATCH_ID)
  FROM (
    SELECT $1::VARCHAR, $2::VARCHAR, METADATA$FILENAME,
           SPLIT_PART(METADATA$FILENAME, '/', 2)
    FROM @INGEST_DB.RAW.RAW_S3/customers/
  )
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.CUSTOMERS_CSV_V1')
  ON_ERROR = SKIP_FILE;

DESC PIPE INGEST_DB.RAW.CUSTOMERS_S3_PIPE;
```

`AUTO_INGEST = TRUE` means cloud notifications feed the pipe; the pipe's `COPY` is fixed at creation. The `FROM` prefixes are siblings, not a common parent. This orders example deliberately uses `CONTINUE`: valid records land in raw, rejected records are retained in the error table, and the verifier/reconciler prevents a partial file or batch from being released. A file with at least one loaded row is `Partially loaded` and does **not** trigger Snowpipe's native file error notification; a file from which no rows load is `Load failed` and can trigger it. Configure both notification paths and don't interpret silence from SNS/Event Grid as evidence that no rows were rejected. Customers remains on `SKIP_FILE` as a separate example.

### 4.3 Connect S3 event notifications

For **each pipe**, inspect the `notification_channel` from `DESC PIPE`. If an existing bucket notification already covers the correct prefix, event type and that same queue, reuse it. If the bucket has no conflicting notification, an S3 administrator configures an event notification:

| Pipe | S3 prefix filter | Event types | Destination |
| --- | --- | --- | --- |
| `ORDERS_S3_PIPE` | `raw/orders/` | All object create events, including multipart completion | SQS ARN shown by `DESC PIPE` |
| `CUSTOMERS_S3_PIPE` | `raw/customers/` | All object create events, including multipart completion | SQS ARN shown by `DESC PIPE` |

In the S3 console: **Bucket → Properties → Event notifications → Create event notification**; select prefix, all object-create events, and the exact Snowflake SQS queue ARN from pipe metadata. For AWS CLI or IaC, update the complete bucket notification configuration through a reviewed merge. `put-bucket-notification-configuration` replaces the bucket's full notification configuration; do not paste a one-entry JSON and erase other teams' triggers.

S3 does not permit overlapping event notifications for the same event types and prefix routed to different destinations. If other consumers need the same event, choose an SNS topic or EventBridge pattern and fan out; do not steal messages from Snowflake's SQS queue. For bucket notification ownership, queues, cross-account policy and regions, follow [Snowflake's AWS setup](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3).

**Alternative: SNS fan-out.** Configure S3 notifications to a standard SNS topic with a policy allowing the specific bucket to publish, then create the pipe with `AWS_SNS_TOPIC = '<topic ARN>'` (do not set `INTEGRATION` simultaneously for this method). Snowflake subscribes its managed SQS queue to the topic. Prefer SNS when other systems need the same object events, or when pipe replication/multi-location resilience is a requirement. EventBridge is appropriate when the organization already centralizes S3 events there; rule targets and delivery retry/dead-letter policy become part of operations.

### 4.4 Test automatic discovery in AWS

First inspect both pipe channels and verify bucket notifications cover the disjoint path and relevant events. Then upload a **new immutable key**, not an existing test key:

```bash
aws s3 cp orders.jsonl.gz \
  "s3://${LAB_BUCKET}/raw/orders/snowpipe-smoke-001/orders.jsonl.gz" \
  --sse AES256 --region "$AWS_REGION" --profile "$AWS_PROFILE"
aws s3 cp customers.csv \
  "s3://${LAB_BUCKET}/raw/customers/snowpipe-smoke-001/customers.csv" \
  --sse AES256 --region "$AWS_REGION" --profile "$AWS_PROFILE"
```

Check pipe status and load history:

```sql
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.ORDERS_S3_PIPE');
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.CUSTOMERS_S3_PIPE');

SELECT FILE_NAME, STATUS, ROW_COUNT, ROW_PARSED, ERROR_COUNT,
       FIRST_ERROR_MESSAGE, LAST_LOAD_TIME
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.COPY_HISTORY(
  TABLE_NAME => 'INGEST_DB.RAW.RAW_ORDERS_PIPE',
  START_TIME => DATEADD('hour', -2, CURRENT_TIMESTAMP())
))
ORDER BY LAST_LOAD_TIME DESC;
```

Expect the new orders file and three orders, and the customers file and two customer rows, subject to the sample fixture. `SYSTEM$PIPE_STATUS` may show `RUNNING` while idle; inspect `pendingFileCount`, last received/forwarded message timestamps, last ingested path/time and errors. The table row count alone does not demonstrate that the specific new file was consumed.

## 5. Azure Blob: Event Grid → Storage Queue → Snowpipe

### 5.1 Storage stage and notification prerequisites

Reuse the Azure stage/integration from the [Stage guide](04_stage_and_storage_integration.md). Notification integration and queue are separate from that **storage integration**:

```text
Azure BlobCreated event
  -> Azure Event Grid subscription
  -> Azure Storage Queue used only by Snowflake
  -> Snowflake notification integration
  -> Snowpipe auto-ingest pipe
```

Use a StorageV2/general-purpose v2 account for the queue. One queue can collect events from multiple Event Grid subscriptions; reserve it for Snowflake. If another consumer reads from the queue, it can remove messages before Snowflake sees them. Create a separate subscription and queue for another consumer.

The Stage guide's hands-on integration is deliberately restricted to an **orders-only** URL, so it cannot create this wider group stage. For a separately approved group landing root, configure an integration whose allowlist and Azure reader identity cover only that parent prefix, then create the shared stage:

```sql
USE ROLE ACCOUNTADMIN;
CREATE STORAGE INTEGRATION INGEST_AZURE_RAW_INT
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'AZURE'
  ENABLED = TRUE
  AZURE_TENANT_ID = '<tenant-id>'
  STORAGE_ALLOWED_LOCATIONS =
    ('azure://<account>.blob.core.windows.net/<container>/landing/')
  COMMENT = 'Approved group landing prefix for Snowpipe orders and customers';
DESC STORAGE INTEGRATION INGEST_AZURE_RAW_INT;
-- Complete Entra consent and grant the returned Snowflake principal read access
-- to this exact container/prefix as documented in the Stage guide.

USE ROLE SECURITYADMIN;
CREATE ROLE IF NOT EXISTS INGEST_STAGE_OWNER;
GRANT ROLE INGEST_STAGE_OWNER TO ROLE SYSADMIN;
GRANT USAGE ON DATABASE INGEST_DB TO ROLE INGEST_STAGE_OWNER;
GRANT USAGE, CREATE STAGE ON SCHEMA INGEST_DB.RAW TO ROLE INGEST_STAGE_OWNER;
GRANT USAGE ON INTEGRATION INGEST_AZURE_RAW_INT TO ROLE INGEST_STAGE_OWNER;

USE ROLE INGEST_STAGE_OWNER;
CREATE STAGE INGEST_DB.RAW.RAW_AZURE
  URL = 'azure://<account>.blob.core.windows.net/<container>/landing/'
  STORAGE_INTEGRATION = INGEST_AZURE_RAW_INT
  DIRECTORY = (ENABLE = FALSE)
  COMMENT = 'Group stage; orders/ and customers/ have separate Snowpipe routes';

GRANT USAGE ON STAGE INGEST_DB.RAW.RAW_AZURE TO ROLE ORDERS_PIPE_OWNER;
GRANT USAGE ON STAGE INGEST_DB.RAW.RAW_AZURE TO ROLE CUSTOMERS_PIPE_OWNER;
```

Do not widen the hands-on `LAB_AZURE_ORDERS_INT` just to make this work. For the existing Azure orders fixture, whose blob keys start `lab/<run>/landing/orders/`, either create the group stage at `.../<container>/lab/<run>/landing/` and filter events for that same `lab/<run>/landing/` prefix, or publish a separate production-shaped fixture under `landing/orders/`. Keep the stage URL, manifest-relative keys, Event Grid subject filters, and pipe `FROM` paths aligned.

### 5.2 Provision queue and prefix-filtered Event Grid subscription

The following commands use an already approved data account/container and create a **dedicated queue** in a general-purpose v2 account. Replace every placeholder. Check `az account show` before making changes. The service principal running the commands needs the relevant Azure control-plane access.

```bash
export AZURE_RESOURCE_GROUP='<resource-group>'
export DATA_STORAGE_ACCOUNT='<blob-account>'
export DATA_CONTAINER='<container>'
export QUEUE_STORAGE_ACCOUNT='<storage-v2-queue-account>'
export QUEUE_NAME='snowpipe-orders-customers'
export QUEUE_RESOURCE_GROUP='<queue-resource-group>'

az provider register --namespace Microsoft.EventGrid
az provider show --namespace Microsoft.EventGrid --query registrationState --output tsv

az storage queue create \
  --name "$QUEUE_NAME" \
  --account-name "$QUEUE_STORAGE_ACCOUNT" \
  --auth-mode login

DATA_ACCOUNT_ID="$(az storage account show \
  --name "$DATA_STORAGE_ACCOUNT" --resource-group "$AZURE_RESOURCE_GROUP" \
  --query id --output tsv)" &&
QUEUE_ACCOUNT_ID="$(az storage account show \
  --name "$QUEUE_STORAGE_ACCOUNT" --resource-group "$QUEUE_RESOURCE_GROUP" \
  --query id --output tsv)" &&
QUEUE_ID="${QUEUE_ACCOUNT_ID}/queueServices/default/queues/${QUEUE_NAME}"
```

Create one Event Grid subscription per data prefix, both targeting the dedicated queue:

```bash
az eventgrid event-subscription create \
  --name snowpipe-orders-created \
  --source-resource-id "$DATA_ACCOUNT_ID" \
  --endpoint-type storagequeue \
  --endpoint "$QUEUE_ID" \
  --included-event-types Microsoft.Storage.BlobCreated \
  --subject-begins-with "/blobServices/default/containers/${DATA_CONTAINER}/blobs/landing/orders/" \
  --advanced-filter data.api stringin CopyBlob PutBlob PutBlockList FlushWithClose SftpCommit

az eventgrid event-subscription create \
  --name snowpipe-customers-created \
  --source-resource-id "$DATA_ACCOUNT_ID" \
  --endpoint-type storagequeue \
  --endpoint "$QUEUE_ID" \
  --included-event-types Microsoft.Storage.BlobCreated \
  --subject-begins-with "/blobServices/default/containers/${DATA_CONTAINER}/blobs/landing/customers/" \
  --advanced-filter data.api stringin CopyBlob PutBlob PutBlockList FlushWithClose SftpCommit
```

`Microsoft.Storage.BlobCreated` is filtered to the exact container/prefix. For Data Lake Storage Gen2 or SFTP, completion events matter: creating a file is not the same as finalizing it; Snowpipe waits for operations such as `FlushWithClose` or `SftpCommit`. Azure supports Event Grid event schema, not CloudEvents schema, for this setup. Verify the Azure CLI version and exact command syntax in the account before deployment.

### 5.3 Create notification integration and authorize Snowflake

Get the queue endpoint and tenant ID:

```bash
az storage account show \
  --name "$QUEUE_STORAGE_ACCOUNT" --resource-group "$QUEUE_RESOURCE_GROUP" \
  --query primaryEndpoints.queue --output tsv
az account show --query tenantId --output tsv
```

As the Snowflake integration administrator:

```sql
USE ROLE ACCOUNTADMIN;
CREATE NOTIFICATION INTEGRATION AZURE_SNOWPIPE_QUEUE_INT
  TYPE = QUEUE
  NOTIFICATION_PROVIDER = AZURE_STORAGE_QUEUE
  ENABLED = TRUE
  AZURE_STORAGE_QUEUE_PRIMARY_URI =
    'https://<queue-account>.queue.core.windows.net/snowpipe-orders-customers'
  AZURE_TENANT_ID = '<tenant-id>';

DESC NOTIFICATION INTEGRATION AZURE_SNOWPIPE_QUEUE_INT;
```

Use the consent/application details returned by `DESC` to authorize Snowflake in the correct Microsoft Entra tenant. Grant Snowflake's queue-reader application the documented `Storage Queue Data Contributor` role scoped to this queue. The role assignment can take several minutes to propagate. Verify the queue URL precisely; if it is wrong, create a corrected notification integration rather than assuming the URI can be changed in place. Grant `USAGE ON INTEGRATION` to the pipe-owner roles:

```sql
GRANT USAGE ON INTEGRATION AZURE_SNOWPIPE_QUEUE_INT
  TO ROLE ORDERS_PIPE_OWNER;
GRANT USAGE ON INTEGRATION AZURE_SNOWPIPE_QUEUE_INT
  TO ROLE CUSTOMERS_PIPE_OWNER;
```

### 5.4 Azure pipes for orders and customers

The example below assumes a group stage rooted at `.../<container>/landing/`, with `orders/` and `customers/` beneath it. If the current Azure stage is orders-only, create the separately reviewed group stage and ensure the storage integration allowlist permits the parent path. Do not expand access without review.

```sql
USE ROLE ORDERS_PIPE_OWNER;
CREATE PIPE INGEST_DB.RAW.ORDERS_AZURE_PIPE
  AUTO_INGEST = TRUE
  INTEGRATION = 'AZURE_SNOWPIPE_QUEUE_INT'
  COMMENT = 'Azure orders prefix; exact path and independent batch verification'
AS
  COPY INTO INGEST_DB.RAW.RAW_ORDERS_PIPE (PAYLOAD, SOURCE_FILE, BATCH_ID)
  FROM (
    SELECT $1, METADATA$FILENAME, SPLIT_PART(METADATA$FILENAME, '/', 2)
    FROM @INGEST_DB.RAW.RAW_AZURE/orders/
  )
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1')
  ON_ERROR = CONTINUE;

USE ROLE CUSTOMERS_PIPE_OWNER;
CREATE PIPE INGEST_DB.RAW.CUSTOMERS_AZURE_PIPE
  AUTO_INGEST = TRUE
  INTEGRATION = 'AZURE_SNOWPIPE_QUEUE_INT'
  COMMENT = 'Azure customers prefix; disjoint path and independent target'
AS
  COPY INTO INGEST_DB.RAW.RAW_CUSTOMERS_PIPE
    (CUSTOMER_ID, CUSTOMER_NAME, SOURCE_FILE, BATCH_ID)
  FROM (
    SELECT $1::VARCHAR, $2::VARCHAR, METADATA$FILENAME,
           SPLIT_PART(METADATA$FILENAME, '/', 2)
    FROM @INGEST_DB.RAW.RAW_AZURE/customers/
  )
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.CUSTOMERS_CSV_V1')
  ON_ERROR = SKIP_FILE;

DESC PIPE INGEST_DB.RAW.ORDERS_AZURE_PIPE;
DESC PIPE INGEST_DB.RAW.CUSTOMERS_AZURE_PIPE;
```

The Azure orders pipe uses the same `CONTINUE` + error-table policy as the S3 orders example; `INTEGRATION` above remains the **inbound** queue integration. Configure a separate outbound `ERROR_INTEGRATION` in §7.4.8. Deploy either the S3 orders pipe or the Azure orders pipe for a feed, not both against the same input.

Azure integration names in the `INTEGRATION` property must match the stored uppercase identifier when unquoted. Each pipe requires its owner to have `USAGE` on its external stage, named format, target insert, database/schema and notification integration, plus `CREATE PIPE` to create it. Exact ownership grants are documented in [Snowpipe access control](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro#label-snowpipe-intro-access-control).

### 5.5 Test finalized Azure files

Use a new immutable object key under each prefix. The orders lab's Azure producer sends three compressed partition objects and a manifest last. Snowpipe sees each data object independently; it does not wait for the manifest. Publish the customers smoke fixture separately under `landing/customers/<unique-batch>/customers.csv`.

```sql
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.ORDERS_AZURE_PIPE');
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.CUSTOMERS_AZURE_PIPE');

SELECT FILE_NAME, STATUS, ROW_COUNT, ERROR_COUNT, FIRST_ERROR_MESSAGE,
       LAST_LOAD_TIME
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.COPY_HISTORY(
  TABLE_NAME => 'INGEST_DB.RAW.RAW_ORDERS_PIPE',
  START_TIME => DATEADD('hour', -2, CURRENT_TIMESTAMP())
))
ORDER BY LAST_LOAD_TIME DESC;
```

Acceptance: observe each expected data key in load history, three partition results, 30 expected orders for the complete orders fixture, and two expected customers in the customer smoke batch. Do not count the control manifest as an orders data file. A `RUNNING` pipe does not prove any particular batch completed.

## 6. Group-stage routing, completeness and downstream publication

### 6.1 The shared stage does not mean one pipe for every table

For a group stage:

```text
@RAW_GROUP/
  orders/<batch>/...
  customers/<batch>/...
```

Create a separate pipe per destination contract:

```text
orders pipe    FROM @RAW_GROUP/orders/     -> RAW_ORDERS
customers pipe FROM @RAW_GROUP/customers/  -> RAW_CUSTOMERS
```

The stage and storage integration can be shared. Formats, pipe owners, targets and data routes remain dataset-specific. The `orders/` and `customers/` paths must be disjoint. Do not add a third “all files” pipe over `@RAW_GROUP/`; it overlaps both routes and can duplicate or misparse rows.

### 6.2 Tables and procedure/task for a downstream publication barrier

This production pattern intentionally allows early file-level landing into raw, but **holds downstream release** until both verifier and Snowflake outcomes agree. The application verifier writes `VERIFIED` only when the delivery contract is satisfied. A scheduled reconciler compares that expectation with the per-file load history. Example control tables:

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.DELIVERY_BATCH (
  DATASET VARCHAR NOT NULL,
  BATCH_ID VARCHAR NOT NULL,
  DELIVERY_STATUS VARCHAR NOT NULL,
  EXPECTED_FILE_COUNT NUMBER NOT NULL,
  EXPECTED_ROW_COUNT NUMBER NOT NULL,
  VERIFIED_AT TIMESTAMP_LTZ,
  LOAD_STATUS VARCHAR NOT NULL DEFAULT 'WAITING',
  RECONCILED_AT TIMESTAMP_LTZ,
  LAST_ERROR VARCHAR,
  UPDATED_AT TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP()
);

CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.DELIVERY_FILE (
  DATASET VARCHAR NOT NULL,
  BATCH_ID VARCHAR NOT NULL,
  FILE_KEY VARCHAR NOT NULL,
  EXPECTED_BYTES NUMBER NOT NULL,
  EXPECTED_ROW_COUNT NUMBER NOT NULL,
  SHA256 VARCHAR NOT NULL,
  SNOWFLAKE_STATUS VARCHAR,
  LOADED_ROWS NUMBER,
  LAST_LOAD_TIME TIMESTAMP_LTZ,
  UPDATED_AT TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP()
);

CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.BATCH_RELEASE (
  DATASET VARCHAR NOT NULL,
  BATCH_ID VARCHAR NOT NULL,
  RELEASE_STATUS VARCHAR NOT NULL,
  RELEASED_AT TIMESTAMP_LTZ,
  COMMENT VARCHAR
);

CREATE OR REPLACE VIEW INGEST_DB.RAW.V_ORDERS_RELEASED AS
SELECT R.PAYLOAD, R.SOURCE_FILE, R.BATCH_ID
  FROM INGEST_DB.RAW.RAW_ORDERS_PIPE R
  JOIN INGEST_DB.OPERATIONS.DELIVERY_FILE F
    ON F.DATASET = 'ORDERS'
   AND F.BATCH_ID = R.BATCH_ID
   AND F.FILE_KEY = R.SOURCE_FILE
   AND F.SNOWFLAKE_STATUS = 'Loaded'
   AND F.LOADED_ROWS = F.EXPECTED_ROW_COUNT
  JOIN INGEST_DB.OPERATIONS.BATCH_RELEASE B
    ON B.DATASET = F.DATASET
   AND B.BATCH_ID = F.BATCH_ID
   AND B.RELEASE_STATUS = 'RELEASED';

CREATE OR REPLACE VIEW INGEST_DB.RAW.V_CUSTOMERS_RELEASED AS
SELECT R.CUSTOMER_ID, R.CUSTOMER_NAME, R.SOURCE_FILE, R.BATCH_ID
  FROM INGEST_DB.RAW.RAW_CUSTOMERS_PIPE R
  JOIN INGEST_DB.OPERATIONS.DELIVERY_FILE F
    ON F.DATASET = 'CUSTOMERS'
   AND F.BATCH_ID = R.BATCH_ID
   AND F.FILE_KEY = R.SOURCE_FILE
   AND F.SNOWFLAKE_STATUS = 'Loaded'
   AND F.LOADED_ROWS = F.EXPECTED_ROW_COUNT
  JOIN INGEST_DB.OPERATIONS.BATCH_RELEASE B
    ON B.DATASET = F.DATASET
   AND B.BATCH_ID = F.BATCH_ID
   AND B.RELEASE_STATUS = 'RELEASED';
```

These standard Snowflake tables do not enforce primary/unique constraints as a concurrency lock. The verifier must serialize inserts and enforce one row per `(DATASET, BATCH_ID)` and `(DATASET, BATCH_ID, FILE_KEY)`; the reconciler below also fails closed if it detects duplicate batch/file keys.

This reconciler is the production-oriented Snowflake-side implementation for the two routes in this guide. It compares exact stage-relative keys with `COPY_HISTORY`, persists each observed result, fails closed on duplicate history matches, and writes a release marker only after every expected file and row count matches. Validate that the `FILE_NAME` values in your account exactly match the manifest's stage-relative keys before enabling downstream consumers.

```sql
CREATE OR REPLACE PROCEDURE INGEST_DB.OPERATIONS.SP_RECONCILE_READY_DELIVERIES()
RETURNS VARCHAR
LANGUAGE JAVASCRIPT
EXECUTE AS OWNER
AS
$$
// S3 deployment. For Azure replace both *_S3_PIPE values with *_AZURE_PIPE.
var routes = {
  ORDERS: {
    target: "INGEST_DB.RAW.RAW_ORDERS_PIPE",
    pipe: "INGEST_DB.RAW.ORDERS_S3_PIPE"
  },
  CUSTOMERS: {
    target: "INGEST_DB.RAW.RAW_CUSTOMERS_PIPE",
    pipe: "INGEST_DB.RAW.CUSTOMERS_S3_PIPE"
  }
};

function run(sqlText, binds) {
  return snowflake.createStatement({sqlText: sqlText, binds: binds || []}).execute();
}

// Snowpipe load history is the source of file-level outcomes, not batch completeness.
run(
  `UPDATE INGEST_DB.OPERATIONS.DELIVERY_BATCH
      SET LOAD_STATUS = 'RECONCILE_REQUIRED',
          LAST_ERROR = 'COPY_HISTORY reconciliation window expired',
          UPDATED_AT = CURRENT_TIMESTAMP()
    WHERE DELIVERY_STATUS = 'VERIFIED'
      AND LOAD_STATUS IN ('WAITING', 'WAITING_FOR_RECONCILIATION')
      AND VERIFIED_AT < DATEADD('day', -13, CURRENT_TIMESTAMP())`
);

var batches = run(
  `SELECT DATASET, BATCH_ID, EXPECTED_FILE_COUNT, EXPECTED_ROW_COUNT
     FROM INGEST_DB.OPERATIONS.DELIVERY_BATCH B
    WHERE DELIVERY_STATUS = 'VERIFIED'
      AND (
        LOAD_STATUS IN ('WAITING', 'WAITING_FOR_RECONCILIATION')
        OR (LOAD_STATUS = 'LOAD_RECONCILED' AND NOT EXISTS (
          SELECT 1
            FROM INGEST_DB.OPERATIONS.BATCH_RELEASE R
           WHERE R.DATASET = B.DATASET
             AND R.BATCH_ID = B.BATCH_ID
             AND R.RELEASE_STATUS = 'RELEASED'
        ))
      )
      AND VERIFIED_AT >= DATEADD('day', -13, CURRENT_TIMESTAMP())
    ORDER BY VERIFIED_AT, DATASET, BATCH_ID
    LIMIT 100`
);
var checked = 0;
var released = 0;
var needsReview = 0;

while (batches.next()) {
  var dataset = batches.getColumnValue(1);
  var batchId = batches.getColumnValue(2);
  var expectedFileCount = Number(batches.getColumnValue(3));
  var expectedRowCount = Number(batches.getColumnValue(4));
  var route = routes[dataset];
  if (!route) throw `No reconciliation route for dataset ${dataset}`;

  var batchKeyRows = run(
    `SELECT COUNT(*)
       FROM INGEST_DB.OPERATIONS.DELIVERY_BATCH
       WHERE DATASET = ? AND BATCH_ID = ?`,
    [dataset, batchId]
  );
  batchKeyRows.next();
  if (Number(batchKeyRows.getColumnValue(1)) !== 1) {
    run(
      `UPDATE INGEST_DB.OPERATIONS.DELIVERY_BATCH
          SET LOAD_STATUS = 'RECONCILE_REQUIRED',
              LAST_ERROR = 'Duplicate verified batch key',
              UPDATED_AT = CURRENT_TIMESTAMP()
        WHERE DATASET = ? AND BATCH_ID = ?
          AND DELIVERY_STATUS = 'VERIFIED'`,
      [dataset, batchId]
    );
    needsReview++;
    continue;
  }

  var expected = run(
    `SELECT FILE_KEY, EXPECTED_ROW_COUNT, COUNT(*) AS KEY_ROWS
       FROM INGEST_DB.OPERATIONS.DELIVERY_FILE
      WHERE DATASET = ? AND BATCH_ID = ?
      GROUP BY FILE_KEY, EXPECTED_ROW_COUNT
      ORDER BY FILE_KEY`,
    [dataset, batchId]
  );
  var files = [];
  var seenKeys = [];
  var expectedRows = 0;
  var duplicateKeys = false;
  while (expected.next()) {
    var key = expected.getColumnValue(1);
    var rows = Number(expected.getColumnValue(2));
    var keyRows = Number(expected.getColumnValue(3));
    if (seenKeys.indexOf(key) >= 0 || keyRows !== 1) duplicateKeys = true;
    seenKeys.push(key);
    files.push({key: key, rows: rows});
    expectedRows += rows;
  }

  if (files.length !== expectedFileCount || expectedRows !== expectedRowCount ||
      duplicateKeys || files.length === 0 || files.length > 1000) {
    run(
      `UPDATE INGEST_DB.OPERATIONS.DELIVERY_BATCH
          SET LOAD_STATUS = 'RECONCILE_REQUIRED',
              LAST_ERROR = 'Expected file ledger is inconsistent or exceeds the configured bound',
              UPDATED_AT = CURRENT_TIMESTAMP()
        WHERE DATASET = ? AND BATCH_ID = ?`,
      [dataset, batchId]
    );
    needsReview++;
    continue;
  }

  var placeholders = files.map(function() { return "?"; }).join(", ");
  var history = run(
    `SELECT FILE_NAME, STATUS, ROW_COUNT, LAST_LOAD_TIME
       FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.COPY_HISTORY(
         TABLE_NAME => '${route.target}',
         START_TIME => DATEADD('day', -14, CURRENT_TIMESTAMP()),
         PIPE_NAME => '${route.pipe}'
       ))
      WHERE FILE_NAME IN (${placeholders})`,
    files.map(function(file) { return file.key; })
  );
  var outcomes = [];
  while (history.next()) {
    var fileName = history.getColumnValue(1);
    var matchingOutcome = null;
    for (var oi = 0; oi < outcomes.length; oi++) {
      if (outcomes[oi].fileName === fileName) {
        matchingOutcome = outcomes[oi];
        break;
      }
    }
    if (matchingOutcome === null) {
      matchingOutcome = {fileName: fileName, entries: []};
      outcomes.push(matchingOutcome);
    }
    var entries = matchingOutcome.entries;
    entries.push({
      status: history.getColumnValue(2),
      rows: history.getColumnValue(3) === null ? null : Number(history.getColumnValue(3)),
      loadedAt: history.getColumnValue(4)
    });
  }

  var allLoaded = true;
  var invalidHistory = false;
  var loadedRows = 0;
  for (var fi = 0; fi < files.length; fi++) {
    var file = files[fi];
    var fileOutcome = null;
    for (var oj = 0; oj < outcomes.length; oj++) {
      if (outcomes[oj].fileName === file.key) {
        fileOutcome = outcomes[oj];
        break;
      }
    }
    var entries = fileOutcome === null ? [] : fileOutcome.entries;
    var status = "NOT_SEEN";
    var rows = null;
    var loadedAt = null;
    if (entries.length > 1) {
      status = "MULTIPLE_HISTORY_ROWS";
      invalidHistory = true;
      allLoaded = false;
    } else if (entries.length === 1) {
      status = entries[0].status;
      rows = entries[0].rows;
      loadedAt = entries[0].loadedAt;
      if (status !== "Loaded" || rows !== file.rows) allLoaded = false;
      if (status === "Loaded" && rows !== file.rows) invalidHistory = true;
      if (status === "Loaded" && rows === file.rows) loadedRows += rows;
      if (status === "Partially loaded" || status === "Load failed" ||
          status === "Load skipped") invalidHistory = true;
    } else {
      allLoaded = false;
    }

    run(
      `UPDATE INGEST_DB.OPERATIONS.DELIVERY_FILE
          SET SNOWFLAKE_STATUS = ?, LOADED_ROWS = ?,
              LAST_LOAD_TIME = ?, UPDATED_AT = CURRENT_TIMESTAMP()
        WHERE DATASET = ? AND BATCH_ID = ? AND FILE_KEY = ?`,
      [status, rows, loadedAt, dataset, batchId, file.key]
    );
  }

  var releaseKeyRows = run(
    `SELECT COUNT(*)
       FROM INGEST_DB.OPERATIONS.BATCH_RELEASE
      WHERE DATASET = ? AND BATCH_ID = ?`,
    [dataset, batchId]
  );
  releaseKeyRows.next();
  var releaseKeyIsUnique = Number(releaseKeyRows.getColumnValue(1)) <= 1;
  if (!releaseKeyIsUnique) invalidHistory = true;
  var reconciled = allLoaded && !invalidHistory && releaseKeyIsUnique &&
    loadedRows === expectedRowCount;
  var finalStatus = reconciled
    ? "LOAD_RECONCILED"
    : (invalidHistory ? "RECONCILE_REQUIRED" : "WAITING_FOR_RECONCILIATION");
  run(
    `UPDATE INGEST_DB.OPERATIONS.DELIVERY_BATCH
        SET LOAD_STATUS = ?, RECONCILED_AT =
              IFF(? = 'LOAD_RECONCILED', COALESCE(RECONCILED_AT, CURRENT_TIMESTAMP()), NULL),
            LAST_ERROR = IFF(? = 'RECONCILE_REQUIRED',
              'One or more files failed or have ambiguous load history', NULL),
            UPDATED_AT = CURRENT_TIMESTAMP()
      WHERE DATASET = ? AND BATCH_ID = ?`,
    [finalStatus, finalStatus, finalStatus, dataset, batchId]
  );

  if (reconciled) {
    run(
      `MERGE INTO INGEST_DB.OPERATIONS.BATCH_RELEASE T
       USING (SELECT ? AS DATASET, ? AS BATCH_ID) S
          ON T.DATASET = S.DATASET AND T.BATCH_ID = S.BATCH_ID
       WHEN MATCHED THEN UPDATE SET RELEASE_STATUS = 'RELEASED',
                                    RELEASED_AT = CURRENT_TIMESTAMP()
       WHEN NOT MATCHED THEN INSERT
         (DATASET, BATCH_ID, RELEASE_STATUS, RELEASED_AT)
         VALUES (S.DATASET, S.BATCH_ID, 'RELEASED', CURRENT_TIMESTAMP())`,
      [dataset, batchId]
    );
    released++;
  } else if (invalidHistory) {
    needsReview++;
  }
  checked++;
}

return JSON.stringify({
  checked: checked, released: released, needsReview: needsReview
});
$$;
```

The procedure is intentionally bounded (100 batches and 1,000 files per batch per invocation), uses exact key equality rather than suffix matching, and requires history for the selected pipe. A file absent from the returned history has `LOADED_ROWS = NULL`, not zero. Its route map is deployment-owned; change both pipe names for Azure and grant `MONITOR` on those pipes. Do not have a second pipe or bulk `COPY` load the same keys into the same target: filtering this history by pipe does not detect duplicate rows inserted by another loader. `COPY_HISTORY` Information Schema retains only a recent window; a file may load **before** its batch verifies, so a recently verified batch can also have expired file evidence. Keep a separate alert for unresolved files and durable snapshots or Account Usage with its latency for long-term audit. If a target is truncated/recreated, or a file is intentionally replayed, stop automatic release and reconcile the replay explicitly.

Create and grant a dedicated owner for this reconciler/task before deployment. The `EXECUTE TASK` privilege is account-level; avoid assigning it to a broad human role:

```sql
USE ROLE SECURITYADMIN;
CREATE ROLE IF NOT EXISTS DELIVERY_RECONCILER_OWNER;
GRANT ROLE DELIVERY_RECONCILER_OWNER TO ROLE SYSADMIN;
GRANT USAGE ON DATABASE INGEST_DB TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT USAGE ON SCHEMA INGEST_DB.OPERATIONS TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT USAGE ON SCHEMA INGEST_DB.RAW TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT CREATE PROCEDURE, CREATE TASK ON SCHEMA INGEST_DB.OPERATIONS
  TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT SELECT, UPDATE ON TABLE INGEST_DB.OPERATIONS.DELIVERY_BATCH
  TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT SELECT, UPDATE ON TABLE INGEST_DB.OPERATIONS.DELIVERY_FILE
  TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT SELECT, INSERT, UPDATE ON TABLE INGEST_DB.OPERATIONS.BATCH_RELEASE
  TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT REFERENCES ON TABLE INGEST_DB.RAW.RAW_ORDERS_PIPE
  TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT REFERENCES ON TABLE INGEST_DB.RAW.RAW_CUSTOMERS_PIPE
  TO ROLE DELIVERY_RECONCILER_OWNER;
-- S3 deployment; for Azure grant MONITOR on ORDERS_AZURE_PIPE and CUSTOMERS_AZURE_PIPE instead.
-- Execute these pipe grants with each pipe owner or an authorized grant administrator.
GRANT MONITOR ON PIPE INGEST_DB.RAW.ORDERS_S3_PIPE TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT MONITOR ON PIPE INGEST_DB.RAW.CUSTOMERS_S3_PIPE TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT USAGE ON WAREHOUSE INGEST_WH TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE DELIVERY_RECONCILER_OWNER;
GRANT OWNERSHIP ON PROCEDURE
  INGEST_DB.OPERATIONS.SP_RECONCILE_READY_DELIVERIES()
  TO ROLE DELIVERY_RECONCILER_OWNER COPY CURRENT GRANTS;
```

The procedure owner needs visibility into `COPY_HISTORY`; `REFERENCES` is used as the narrow table privilege instead of granting raw-row read access. The procedure is transferred to this role so `EXECUTE AS OWNER` uses the intended least-privilege context. Create and resume the task under the same role:

```sql
USE ROLE DELIVERY_RECONCILER_OWNER;
CREATE TASK INGEST_DB.OPERATIONS.TSK_RECONCILE_DELIVERIES
  WAREHOUSE = INGEST_WH
  SCHEDULE = '1 MINUTE'
  OVERLAP_POLICY = NO_OVERLAP
AS
  CALL INGEST_DB.OPERATIONS.SP_RECONCILE_READY_DELIVERIES();

ALTER TASK INGEST_DB.OPERATIONS.TSK_RECONCILE_DELIVERIES RESUME;
```

Downstream views/dbt orchestration should filter to the durable `BATCH_RELEASE` ledger or use a publication view that joins only `RELEASED` batches. Do not delete partial raw rows as a way to simulate transactionality. Grant the task/procedure owner only the table, pipe-history, and task privileges needed to perform these operations; do not grant human analysts ownership of the release procedure.

Continue with [dbt Projects on Snowflake: release, build, and publish](../Snowflake_dbt_projects.md#5-shared-production-foundation-release-build-and-publish) to use `V_ORDERS_RELEASED` as the orders input, validate corrections and replay, and keep BI on its last good publication when a dbt test fails.

### 6.3 Event per object versus manifest-last batch

| Mode | When data becomes visible in raw | Completeness gate | Best use |
| --- | --- | --- | --- |
| Snowpipe per-file | After each finalized file notification is handled | Reconciler blocks downstream release | Low latency, raw is an arrival ledger |
| Verifier-gated `COPY` | After manifest and every data object is verified | Loader submits exact manifest file set | Batch must be complete before any load |
| Snowpipe + queue of released batches | Raw files arrive early; downstream requires batch release | Separate release view / task | Low latency plus atomic-ish consumer interface |

The third design has more control tables and latency than per-file raw consumption, but supports consumers requiring complete batches. It still does not make multiple table writes one atomic storage transaction; the release marker is the consumer-visible commit boundary.

## 7. Production operations: monitoring and debugging

### 7.1 One health query per pipe

`SYSTEM$PIPE_STATUS` requires ownership or `MONITOR` on the pipe. Run it for each pipe:

```sql
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.ORDERS_S3_PIPE');
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.CUSTOMERS_S3_PIPE');
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.ORDERS_AZURE_PIPE');
SELECT SYSTEM$PIPE_STATUS('INGEST_DB.RAW.CUSTOMERS_AZURE_PIPE');
```

Track `executionState`, `pendingFileCount`, `oldestPendingFilePath`, `oldestFileTimestamp`, `lastReceivedMessageTimestamp`, `lastForwardedMessageTimestamp`, `lastIngestedTimestamp`, `lastIngestedFilePath`, `error` and `fault`. `RUNNING` may be idle; it is not an ingestion SLA. A rising oldest-pending age is more actionable than a single poll.

### 7.2 File history and errors

```sql
SELECT FILE_NAME, STATUS, ROW_COUNT, ROW_PARSED, FILE_SIZE,
       ERROR_COUNT, FIRST_ERROR_MESSAGE, LAST_LOAD_TIME, PIPE_NAME
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.COPY_HISTORY(
  TABLE_NAME => 'INGEST_DB.RAW.RAW_ORDERS_PIPE',
  START_TIME => DATEADD('hour', -24, CURRENT_TIMESTAMP()),
  PIPE_NAME => 'INGEST_DB.RAW.ORDERS_S3_PIPE'
))
ORDER BY LAST_LOAD_TIME DESC;
```

`COPY_HISTORY` reports file status including `Loaded`, `Partially loaded`, `Load failed`, `Load skipped`, or in-progress states. The orders pipe above transforms semi-structured JSON in its `COPY` statement, so `VALIDATE_PIPE_LOAD` does **not** support this pipe; use `COPY_HISTORY` for file outcomes and `ERROR_TABLE` for rejected rows. For other compatible pipes, `VALIDATE_PIPE_LOAD` has its own limitations, including transformed semi-structured data and `MATCH_BY_COLUMN_NAME`. `COPY_HISTORY` Information Schema is limited to its documented recent period; use `SNOWFLAKE.ACCOUNT_USAGE.COPY_HISTORY` for longer history with view latency.

### 7.3 Failure matrix

| Symptom | Likely layer | Evidence / action |
| --- | --- | --- |
| New blob exists; no queue message | Producer finalization, Event Grid subscription/filter, S3 notification config | Compare exact object-created operation, prefix casing, event schema and provider notification diagnostics |
| Queue has messages; pipe has no progress | Queue permissions/integration, pipe pause/stale state | `SYSTEM$PIPE_STATUS`, queue access role, notification integration, channel timestamps |
| `STALLED_STAGE_PERMISSION_ERROR` | Storage integration/IAM/network | `DESC STAGE`, allowed prefix, cloud principal role, firewall/private endpoint, verify with a single object |
| `STALLED_COMPILATION_ERROR` | Pipe `COPY`, dropped format/table, changed grants | `DESC PIPE`, `SHOW PIPES` invalid reason; restore dependency or carefully recreate pipe |
| Pipe `RUNNING`, file missing from target | Event never matched, path doesn't match pipe, history hasn't advanced, file skipped | Inspect status timestamps, `COPY_HISTORY`, event filters and exact pipe path |
| `Partially loaded` file | `ON_ERROR = CONTINUE` or row-level errors | Inspect error table; block batch release and correct/replay with explicit policy |
| Only old objects missing | Notifications were configured after publication or delivery gap | Use controlled `ALTER PIPE ... REFRESH` for eligible recent files, or explicit `COPY` for older/backfill files |
| After path change, pipe stops | Stage URL altered or notification path no longer matches | Keep stage stable; migrate in parallel, pause/reconcile/cut over, inspect `STOPPED_STAGE_ALTERED` |
| No Snowpipe error alert but incomplete rows | `CONTINUE` partial load | Reconcile file/error-table data; absence of notification is not success |

### 7.4 Alerting and SLOs

The key question is not just **“is the pipe running?”** but **“did the expected delivery reach the consumer, completely and on time?”** A pipe can be `RUNNING` with no backlog while the producer is down or the event subscription has the wrong prefix. Conversely, Snowpipe can load the first file **before** the manifest is verified; measuring only from verification hides that earlier work.

The following is an end-to-end **orders/S3** monitoring implementation on top of §6.2. For Azure use the Azure pipe and its corresponding notification path; do not operate both sets of example pipes on the same input. Thresholds, schedules and objectives below are examples for an hourly delivery, not Snowflake guarantees.

#### 7.4.1 Define the clocks, owners and acceptance criteria

```text
source expects batch ──→ object finalized ──→ event reaches Snowpipe ──→ file loaded
       │                                                              │
       └──→ manifest + verifier ──→ VERIFIED ──→ file reconciliation ──→ RELEASED
```

| Signal / example objective | Calculation and source | Alert and first owner |
| --- | --- | --- |
| Expected delivery | One independently registered hourly slot; `VERIFIED` by 10 minutes after the slot, released by 20 minutes. | Missing verification after its deadline: source/verifier owner. Page data platform if consumer release deadline also passes. |
| Object event → load | `last_load_time - object_created_event_time` **for the same key/version**. This needs a separately captured cloud event timestamp or trusted producer-finalization timestamp. | Example p95 ≤ 5 minutes for successfully loaded files, plus missing-file alert. Storage/event owner for a lost notification. |
| Snowpipe received → load | `LAST_LOAD_TIME - PIPE_RECEIVED_TIME` in `COPY_HISTORY`: Snowflake's receipt-to-final-load approximation, **not** cloud-event-to-load. | Example p95 ≤ 3 minutes over a sufficiently populated 24-hour window. Platform investigates persistent high latency. |
| Oldest pending file | `now - oldestFileTimestamp` from `SYSTEM$PIPE_STATUS`, only when `pendingFileCount > 0`. | Example alert at 5 minutes. Pipe/warehouse team investigates a stalled pipe or throttling. This is not the age of an unseen cloud event. |
| Expected files confirmed | Count exact manifest keys with `SNOWFLAKE_STATUS = 'Loaded'` and matching loaded/expected rows / verified `EXPECTED_FILE_COUNT`. | Page on incomplete batch at release deadline; review an explicit failed/partial status earlier. `NOT_SEEN` means **unknown**, not zero loaded. |
| Verification → reconciliation | `RECONCILED_AT - VERIFIED_AT`, measured for completed verified batches; separately alert for currently waiting batches older than 5 minutes. | Reconciler owner. Include oldest waiting batch, because p95 of completed work excludes stuck batches. |
| Rejected rows / partial files | `COPY_HISTORY.STATUS` and `ERROR_COUNT`, plus `ERROR_TABLE` when enabled. With the orders pipe's `CONTINUE`, a partial file does not emit a native error notification; the error-table alert is the row-level signal. | Alert on row rejects and failed files. Source owner repairs/re-publishes; platform keeps the original batch unreleased. |
| Notification channel | Pipe status `channelErrorMessage` / `lastErrorRecordTimestamp` for Azure/GCS, event table and provider-side metrics; see below. | Cloud platform investigates channel permissions, failed deliveries or dead letters. S3 does not emit Snowflake channel-error events. |
| Reconciliation → release | `RELEASED_AT - RECONCILED_AT`; measure the completed population **and** page for reconciled but unreleased work after the release deadline. | Publisher/product owner. In §6.2 the reconciler itself writes the release marker; a failed write or stopped task can still leave it missing. |

For example, set **99% of due slots released by their deadline** over 30 days. Count one expected slot once, including missing and late slots in the denominator; a late success does not erase the historical miss. Separately track completed-file p95 latency and its sample count; do not calculate p95 only on successes and call it end-to-end availability. Select thresholds from observed traffic and agreed consumer SLAs. If a scheduled interval can legitimately be empty, specify an explicit empty-delivery acknowledgement or independent heartbeat; the §6.2 reconciler currently requires at least one file and cannot release an empty batch without an approved extension.

#### 7.4.2 Register what should arrive independently

`DELIVERY_BATCH` is inserted **after** verification. Therefore it cannot tell you that a batch never arrived. The following separate schedule is populated *before* delivery by the source scheduler or contract service. The expected `BATCH_ID` must be the same ID the verifier later writes to `DELIVERY_BATCH`; use a scheduled slot ID rather than deriving it from the date of the latest object. The source scheduler must create future rows ahead of time; an independent external check must alert if its schedule coverage is missing.

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY (
  DATASET VARCHAR NOT NULL,
  BATCH_ID VARCHAR NOT NULL,
  VERIFY_DUE_AT TIMESTAMP_LTZ NOT NULL,
  RELEASE_DUE_AT TIMESTAMP_LTZ NOT NULL,
  OWNER_TEAM VARCHAR NOT NULL,
  SUPERSEDED_BY_BATCH_ID VARCHAR,
  SUPERSEDED_AT TIMESTAMP_LTZ,
  SUPERSESSION_REASON VARCHAR,
  SUPERSESSION_APPROVED_BY VARCHAR
);

-- Apply once if the schedule table already exists.
ALTER TABLE INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY
  ADD COLUMN IF NOT EXISTS SUPERSEDED_BY_BATCH_ID VARCHAR;
ALTER TABLE INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY
  ADD COLUMN IF NOT EXISTS SUPERSEDED_AT TIMESTAMP_LTZ;
ALTER TABLE INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY
  ADD COLUMN IF NOT EXISTS SUPERSESSION_REASON VARCHAR;
ALTER TABLE INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY
  ADD COLUMN IF NOT EXISTS SUPERSESSION_APPROVED_BY VARCHAR;

-- Disposable test only: no corresponding DELIVERY_BATCH is inserted.
INSERT INTO INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY
  (DATASET, BATCH_ID, VERIFY_DUE_AT, RELEASE_DUE_AT, OWNER_TEAM)
SELECT 'ORDERS', 'monitor-missing-001',
       DATEADD('minute', -15, CURRENT_TIMESTAMP()),
       DATEADD('minute', -5, CURRENT_TIMESTAMP()),
       'DATA_PLATFORM';
```

Production writes concrete timestamps including a time zone and checks `VERIFY_DUE_AT <= RELEASE_DUE_AT`. Serialize the schedule writer and enforce one `(DATASET, BATCH_ID)` in application logic: a standard-table `UNIQUE` declaration is not enforced. Don't remove a missed slot to make the dashboard green. A corrected replacement batch may supersede an old failed slot only after the replacement is released; record the replacement ID, reason, timestamp and approving Snowflake user in the old schedule row. The batch health view stops paging that resolved incident, but the old due slot remains in the SLO denominator and its original miss is not erased. Schedule cancellations and intentionally empty intervals need similarly audited source decisions and explicit semantics.

#### 7.4.3 Sample pipe status without scanning object storage

Create a restricted status table and a scheduled sampler. The task calls the Snowflake API for **one known pipe**; it does not `LIST` the bucket. Snapshots are useful when the current pipe is healthy but was stalled five minutes ago. Object paths and error text can be sensitive; restrict this table and set an approved retention policy.

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.SNOWPIPE_STATUS_SAMPLE (
  PIPE_FQN VARCHAR NOT NULL,
  SAMPLED_AT TIMESTAMP_LTZ NOT NULL,
  STATUS_JSON VARIANT NOT NULL
);

-- As the sampler/task owner, after applying the grants below:
CREATE TASK INGEST_DB.OPERATIONS.TSK_SAMPLE_ORDERS_PIPE
  WAREHOUSE = MONITOR_WH
  SCHEDULE = '1 MINUTE'
  OVERLAP_POLICY = NO_OVERLAP
AS
  INSERT INTO INGEST_DB.OPERATIONS.SNOWPIPE_STATUS_SAMPLE
    (PIPE_FQN, SAMPLED_AT, STATUS_JSON)
  SELECT 'INGEST_DB.RAW.ORDERS_S3_PIPE', CURRENT_TIMESTAMP(),
         PARSE_JSON(SYSTEM$PIPE_STATUS('INGEST_DB.RAW.ORDERS_S3_PIPE'));

ALTER TASK INGEST_DB.OPERATIONS.TSK_SAMPLE_ORDERS_PIPE RESUME;
```

For Azure replace **both** pipe names above with `INGEST_DB.RAW.ORDERS_AZURE_PIPE`. The task owner needs `MONITOR` on that exact pipe, database/schema/warehouse `USAGE`, schema `CREATE TASK`, account `EXECUTE TASK`, and `INSERT` on the sample table. Use a monitoring role with no raw-data or release-marker write access; the procedure's role in §6.2 is separate. A failed `SYSTEM$PIPE_STATUS` call fails the task rather than recording a healthy snapshot. Alert on missing samples independently, including from outside Snowflake.

```sql
-- Exact snapshots: JSON field names are case-sensitive.
SELECT SAMPLED_AT,
       STATUS_JSON:executionState::STRING AS EXECUTION_STATE,
       STATUS_JSON:pendingFileCount::NUMBER AS PENDING_FILES,
       STATUS_JSON:oldestPendingFilePath::STRING AS OLDEST_FILE,
       STATUS_JSON:oldestFileTimestamp::STRING AS OLDEST_QUEUED_RAW,
       STATUS_JSON:lastReceivedMessageTimestamp::STRING AS LAST_RECEIVED,
       STATUS_JSON:lastForwardedMessageTimestamp::STRING AS LAST_FORWARDED,
       STATUS_JSON:lastIngestedTimestamp::STRING AS LAST_INGESTED,
       STATUS_JSON:numOutstandingMessagesOnChannel::NUMBER AS CHANNEL_MESSAGES,
       STATUS_JSON:channelErrorMessage::STRING AS CHANNEL_ERROR,
       STATUS_JSON:lastErrorRecordTimestamp::STRING AS CHANNEL_ERROR_AT,
       STATUS_JSON:error::STRING AS PIPE_ERROR
FROM INGEST_DB.OPERATIONS.SNOWPIPE_STATUS_SAMPLE
WHERE PIPE_FQN = 'INGEST_DB.RAW.ORDERS_S3_PIPE'
ORDER BY SAMPLED_AT DESC
LIMIT 20;
```

`lastReceivedMessageTimestamp` can refer to an event for a **different prefix** on a shared channel; `lastForwardedMessageTimestamp` applies to a matching event. Neither proves all expected files arrived. `numOutstandingMessagesOnChannel` is channel-level and may be shared across pipes; it is not the number of unprocessed orders. `lastIngestedTimestamp` being old is an alert only if the source is expected to be active. A paused or stale pipe's pending count is not an unlimited inventory of lost events.

For the oldest-file age below, Snowflake's status reference calls `oldestFileTimestamp` a timestamp but does not guarantee a single JSON textual representation. The example uses `TRY_TO_TIMESTAMP_LTZ` on its text: validate the actual raw value, unit, time zone and conversion against a known pending test file in **your** account. If it does not parse, the monitor emits `PIPE_STATUS_INCOMPLETE`, not a zero age. If numeric epochs need a provider-specific conversion, document and test the actual unit before changing the expression; do not guess.

#### 7.4.4 Build a batch and pipe incident view

This view combines the source schedule with the **actual §6.2** `DELIVERY_BATCH`, `DELIVERY_FILE` and `BATCH_RELEASE` tables. A verified delivery with only two of three files is different from a delivery that never verified. A `RELEASED` marker is the publication gate in this guide; it is **not** a downstream business-quality or consumer-processing guarantee.

```sql
CREATE VIEW IF NOT EXISTS INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_BATCH_HEALTH AS
WITH files AS (
  SELECT DATASET, BATCH_ID, COUNT(*) AS REGISTERED_FILES,
         COUNT_IF(SNOWFLAKE_STATUS = 'Loaded'
                  AND LOADED_ROWS = EXPECTED_ROW_COUNT) AS CONFIRMED_FILES
  FROM INGEST_DB.OPERATIONS.DELIVERY_FILE
  WHERE DATASET = 'ORDERS'
  GROUP BY DATASET, BATCH_ID
)
SELECT E.DATASET, E.BATCH_ID, E.OWNER_TEAM, E.VERIFY_DUE_AT, E.RELEASE_DUE_AT,
       E.SUPERSEDED_BY_BATCH_ID, E.SUPERSEDED_AT, E.SUPERSESSION_REASON,
       B.VERIFIED_AT, B.LOAD_STATUS, B.RECONCILED_AT, B.LAST_ERROR,
       B.EXPECTED_FILE_COUNT, B.EXPECTED_ROW_COUNT,
       F.REGISTERED_FILES, COALESCE(F.CONFIRMED_FILES, 0) AS CONFIRMED_FILES,
       R.RELEASE_STATUS, R.RELEASED_AT,
       CASE
         WHEN B.BATCH_ID IS NULL THEN NULL
         WHEN B.EXPECTED_FILE_COUNT <= 0 THEN NULL
         ELSE COALESCE(F.CONFIRMED_FILES, 0) / B.EXPECTED_FILE_COUNT
       END AS CONFIRMED_FILE_RATIO,
       CASE
         WHEN E.SUPERSEDED_BY_BATCH_ID IS NOT NULL THEN NULL
         WHEN R.RELEASE_STATUS = 'RELEASED' AND R.RELEASED_AT IS NOT NULL
          AND B.LOAD_STATUS = 'LOAD_RECONCILED' THEN NULL
         WHEN R.RELEASE_STATUS = 'RELEASED' AND R.RELEASED_AT IS NOT NULL
           THEN 'RELEASE_INCONSISTENT'
         WHEN B.BATCH_ID IS NULL AND CURRENT_TIMESTAMP() >= E.VERIFY_DUE_AT
           THEN 'DELIVERY_NOT_VERIFIED'
         WHEN B.LOAD_STATUS = 'RECONCILE_REQUIRED' THEN 'RECONCILIATION_REQUIRED'
         WHEN CURRENT_TIMESTAMP() >= E.RELEASE_DUE_AT THEN 'RELEASE_OVERDUE'
         WHEN B.LOAD_STATUS IN ('WAITING', 'WAITING_FOR_RECONCILIATION')
          AND CURRENT_TIMESTAMP() >= DATEADD('minute', 5, B.VERIFIED_AT)
           THEN 'FILES_WAITING'
         WHEN B.LOAD_STATUS = 'LOAD_RECONCILED'
          AND CURRENT_TIMESTAMP() >= DATEADD('minute', 5, B.RECONCILED_AT)
           THEN 'PUBLICATION_STALLED'
       END AS ISSUE_CODE,
       E.SUPERSEDED_BY_BATCH_ID IS NULL
         AND NOT (COALESCE(R.RELEASE_STATUS, '') = 'RELEASED' AND R.RELEASED_AT IS NOT NULL
            AND COALESCE(B.LOAD_STATUS, '') = 'LOAD_RECONCILED')
         AND CURRENT_TIMESTAMP() >= E.RELEASE_DUE_AT AS CONSUMER_OVERDUE
FROM INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY E
LEFT JOIN INGEST_DB.OPERATIONS.DELIVERY_BATCH B
  ON B.DATASET = E.DATASET AND B.BATCH_ID = E.BATCH_ID
 AND B.DELIVERY_STATUS = 'VERIFIED'
LEFT JOIN files F ON F.DATASET = E.DATASET AND F.BATCH_ID = E.BATCH_ID
LEFT JOIN INGEST_DB.OPERATIONS.BATCH_RELEASE R
  ON R.DATASET = E.DATASET AND R.BATCH_ID = E.BATCH_ID
WHERE E.DATASET = 'ORDERS';

SELECT DATASET, BATCH_ID, ISSUE_CODE, CONSUMER_OVERDUE, LOAD_STATUS,
       EXPECTED_FILE_COUNT, REGISTERED_FILES, CONFIRMED_FILES,
       CONFIRMED_FILE_RATIO, VERIFIED_AT, RECONCILED_AT, RELEASED_AT
FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_BATCH_HEALTH
WHERE ISSUE_CODE IS NOT NULL
ORDER BY RELEASE_DUE_AT;
```

`CONFIRMED_FILES = 0` counts positive confirmations; it does **not** say no raw rows have landed. The ratio is diagnostic; `LOAD_RECONCILED` remains the release authority because it checks manifest totals and ambiguous history. `RELEASE_INCONSISTENT` signals a release marker without a matching reconciled batch: investigate immediately and restrict consumer access as needed, since the §6.2 release view does not itself check the batch state. The monitoring view relies on the unique batch/file/release keys and single-writer invariants in §6.2. Audit duplicates and failed reconciliation tasks independently; do not use a duplicated join as an SLO denominator.

```sql
CREATE VIEW IF NOT EXISTS INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_PIPE_HEALTH AS
WITH latest AS (
  SELECT SAMPLED_AT, STATUS_JSON
  FROM INGEST_DB.OPERATIONS.SNOWPIPE_STATUS_SAMPLE
  WHERE PIPE_FQN = 'INGEST_DB.RAW.ORDERS_S3_PIPE'
  QUALIFY ROW_NUMBER() OVER (ORDER BY SAMPLED_AT DESC) = 1
), status AS (
  SELECT L.SAMPLED_AT, L.STATUS_JSON,
         L.STATUS_JSON:executionState::STRING AS EXECUTION_STATE,
         TRY_TO_NUMBER(L.STATUS_JSON:pendingFileCount::STRING) AS PENDING_FILES,
         TRY_TO_TIMESTAMP_LTZ(L.STATUS_JSON:oldestFileTimestamp::STRING) AS OLDEST_QUEUED_AT,
         L.STATUS_JSON:channelErrorMessage::STRING AS CHANNEL_ERROR,
         TRY_TO_TIMESTAMP_LTZ(L.STATUS_JSON:lastErrorRecordTimestamp::STRING) AS CHANNEL_ERROR_AT
  FROM (SELECT 1 AS ID) seed
  LEFT JOIN latest L ON TRUE
)
SELECT *,
       IFF(PENDING_FILES > 0 AND OLDEST_QUEUED_AT <= CURRENT_TIMESTAMP(),
           DATEDIFF('second', OLDEST_QUEUED_AT, CURRENT_TIMESTAMP()), NULL) AS OLDEST_PENDING_SECONDS,
       CASE
         WHEN SAMPLED_AT IS NULL OR SAMPLED_AT < DATEADD('minute', -5, CURRENT_TIMESTAMP())
           THEN 'SAMPLER_STALE'
         WHEN EXECUTION_STATE IS NULL OR PENDING_FILES IS NULL OR PENDING_FILES < 0
           THEN 'PIPE_STATUS_INCOMPLETE'
         WHEN EXECUTION_STATE <> 'RUNNING' THEN 'PIPE_NOT_RUNNING'
         WHEN CHANNEL_ERROR IS NOT NULL AND CHANNEL_ERROR_AT IS NULL THEN 'PIPE_STATUS_INCOMPLETE'
         WHEN CHANNEL_ERROR IS NOT NULL
          AND CHANNEL_ERROR_AT >= DATEADD('minute', -10, CURRENT_TIMESTAMP())
           THEN 'NOTIFICATION_CHANNEL_ERROR'
         WHEN PENDING_FILES > 0 AND (OLDEST_QUEUED_AT IS NULL OR OLDEST_QUEUED_AT > CURRENT_TIMESTAMP())
           THEN 'PIPE_STATUS_INCOMPLETE'
         WHEN PENDING_FILES > 0 AND OLDEST_QUEUED_AT <= DATEADD('minute', -5, CURRENT_TIMESTAMP())
           THEN 'PIPE_BACKLOG'
       END AS ISSUE_CODE
FROM status;

SELECT SAMPLED_AT, EXECUTION_STATE, PENDING_FILES, OLDEST_PENDING_SECONDS,
       CHANNEL_ERROR_AT, ISSUE_CODE
FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_PIPE_HEALTH;
```

For Azure, use `ORDERS_AZURE_PIPE` in the view filter as well as the sampler. A last channel error is historical, not necessarily a currently failing queue; investigate new/recent errors, verify recovery with successful event flow, and deduplicate by channel/error occurrence. Pipe-level pending-file age and cloud-queue oldest-message age are different metrics.

#### 7.4.5 Send actionable alerts; monitor the monitor

In a disposable environment, create one scheduled alert covering the two views. The action sends a **summary of up to 20 currently affected batches** and the pipe issue; it does not include raw rows or error messages. It intentionally repeats while an incident remains open. Production incident routing should correlate by `(environment, pipe/dataset, batch_id, issue_code)`, deduplicate repeated sends, escalate when `CONSUMER_OVERDUE` becomes true and record acknowledgement and resolution. A `SYSTEM$SEND_EMAIL` success is request acceptance, not proof the recipient read it.

An administrator first creates an email integration for a **verified Snowflake user address** and a monitoring warehouse `MONITOR_WH`; replace the address in both places. The integration's `ALLOWED_RECIPIENTS` must include it. If the [`COPY` guide's email integration](06_copy_into_batch_loading.md#63-reference-alert-from-signal-to-notification-and-recovery) already exists and is approved for the same recipient, reuse it instead of creating another.

```sql
CREATE NOTIFICATION INTEGRATION SNOWPIPE_OPS_EMAIL
  TYPE = EMAIL
  ENABLED = TRUE
  ALLOWED_RECIPIENTS = ('ops@example.com');

-- DDL/grants must be run by the appropriate object owners / role administrator.
CREATE ROLE IF NOT EXISTS SNOWPIPE_MONITOR_OWNER;
GRANT USAGE ON DATABASE INGEST_DB TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT USAGE, CREATE TASK, CREATE PROCEDURE, CREATE ALERT
  ON SCHEMA INGEST_DB.OPERATIONS TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT USAGE ON SCHEMA INGEST_DB.RAW TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT USAGE ON WAREHOUSE MONITOR_WH TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT EXECUTE ALERT ON ACCOUNT TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT MONITOR ON PIPE INGEST_DB.RAW.ORDERS_S3_PIPE TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT INSERT ON TABLE INGEST_DB.OPERATIONS.SNOWPIPE_STATUS_SAMPLE TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT SELECT ON VIEW INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_BATCH_HEALTH TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT SELECT ON VIEW INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_PIPE_HEALTH TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT SELECT, SELECT ERROR TABLE ON TABLE INGEST_DB.RAW.RAW_ORDERS_PIPE
  TO ROLE SNOWPIPE_MONITOR_OWNER;
GRANT USAGE ON INTEGRATION SNOWPIPE_OPS_EMAIL TO ROLE SNOWPIPE_MONITOR_OWNER;
```

For Azure substitute `ORDERS_AZURE_PIPE` everywhere this monitoring example filters or grants on `ORDERS_S3_PIPE`, including the sampler, procedure, alert condition and error-table query. Assign the role to the authorized deployment principal, then create the sampler in §7.4.3 and the procedure/alert below as `SNOWPIPE_MONITOR_OWNER`. This alert role receives access to the restricted orders error table because it checks whether rejected rows exist; do not grant it to a general analyst role. The deployment role that owns the two health views needs access to their underlying tables.

```sql
USE ROLE SNOWPIPE_MONITOR_OWNER;

CREATE PROCEDURE INGEST_DB.OPERATIONS.SP_NOTIFY_SNOWPIPE_ORDERS()
RETURNS VARCHAR
LANGUAGE SQL
EXECUTE AS OWNER
AS
$$
DECLARE
  body VARCHAR;
  sent BOOLEAN;
  rejected_rows NUMBER;
  send_failed EXCEPTION (-20002, 'Snowpipe notification was not accepted');
BEGIN
  SELECT COUNT(*) INTO :rejected_rows
  FROM ERROR_TABLE(INGEST_DB.RAW.RAW_ORDERS_PIPE)
  WHERE ERROR_METADATA:service::STRING = 'snowpipe'
    AND ERROR_METADATA:details:pipe_name::STRING = 'INGEST_DB.RAW.ORDERS_S3_PIPE';

  SELECT 'Runbook: Snowpipe guide 7.4. Inspect the health views and restricted orders error table. ' ||
         'Retained rejected rows=' || TO_VARCHAR(:rejected_rows) || '. ' ||
         COALESCE(LISTAGG(DESCRIPTION, ' | ') WITHIN GROUP (ORDER BY PRIORITY, DESCRIPTION),
                  'No current issue; check whether it resolved during evaluation.')
    INTO :body
  FROM (
    SELECT 0 AS PRIORITY, 'pipe=' || COALESCE(ISSUE_CODE, 'unknown') AS DESCRIPTION
    FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_PIPE_HEALTH
    WHERE ISSUE_CODE IS NOT NULL
    UNION ALL
    SELECT IFF(CONSUMER_OVERDUE, 1, 2),
           'batch=' || BATCH_ID || ', issue=' || ISSUE_CODE ||
           ', consumer_overdue=' || TO_VARCHAR(CONSUMER_OVERDUE) ||
           ', files=' || TO_VARCHAR(CONFIRMED_FILES) || '/' ||
             COALESCE(TO_VARCHAR(EXPECTED_FILE_COUNT), 'unknown')
    FROM (
      SELECT * FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_BATCH_HEALTH
      WHERE ISSUE_CODE IS NOT NULL
      ORDER BY CONSUMER_OVERDUE DESC, RELEASE_DUE_AT, BATCH_ID
      LIMIT 20
    )
  );
  CALL SYSTEM$SEND_EMAIL('SNOWPIPE_OPS_EMAIL', 'ops@example.com',
                         'Snowpipe ORDERS requires investigation', :body) INTO :sent;
  IF (sent IS NULL OR NOT sent) THEN
    RAISE send_failed;
  END IF;
  RETURN 'Notification accepted';
END;
$$;

CREATE ALERT INGEST_DB.OPERATIONS.ALRT_SNOWPIPE_ORDERS
  WAREHOUSE = MONITOR_WH
  SCHEDULE = '5 MINUTE'
  IF (EXISTS (
    SELECT 1 FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_BATCH_HEALTH
    WHERE ISSUE_CODE IS NOT NULL
    UNION ALL
    SELECT 1 FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_PIPE_HEALTH
    WHERE ISSUE_CODE IS NOT NULL
    UNION ALL
    SELECT 1
    FROM ERROR_TABLE(INGEST_DB.RAW.RAW_ORDERS_PIPE)
    WHERE ERROR_METADATA:service::STRING = 'snowpipe'
      AND ERROR_METADATA:details:pipe_name::STRING = 'INGEST_DB.RAW.ORDERS_S3_PIPE'
  ))
  THEN CALL INGEST_DB.OPERATIONS.SP_NOTIFY_SNOWPIPE_ORDERS();

ALTER ALERT INGEST_DB.OPERATIONS.ALRT_SNOWPIPE_ORDERS RESUME;
```

The alert treats all issues as notifications; the recipient must implement the stated page/ticket routing and use the view for items beyond the first 20. It deliberately repeats while error rows remain in `ERROR_TABLE`; correlate incidents by environment, pipe, file and row, and clear/retain evidence only through an audited retention process. To notify only once per new reject, use a stream on a view of the error table and a durable incident inbox as described in §9. A production receiver should have a runbook link, durable incident IDs, deduplication, retry/dead-letter handling, and an independent `PAGE` for consumer deadline breaches. Don't put raw data, source records or secrets in notifications.

```sql
-- Run as the alert owner; include failures and no recent evaluations in the watchdog.
SHOW ALERTS LIKE 'ALRT_SNOWPIPE_ORDERS' IN SCHEMA INGEST_DB.OPERATIONS;
SELECT SCHEDULED_TIME, COMPLETED_TIME, STATE, CONDITION_QUERY_ID, ACTION_QUERY_ID,
       SQL_ERROR_CODE, SQL_ERROR_MESSAGE
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.ALERT_HISTORY(
  SCHEDULED_TIME_RANGE_START => DATEADD('hour', -2, CURRENT_TIMESTAMP()),
  SCHEDULED_TIME_RANGE_END => CURRENT_TIMESTAMP(),
  ALERT_NAME => 'ALRT_SNOWPIPE_ORDERS',
  RESULT_LIMIT => 100
))
WHERE DATABASE_NAME = 'INGEST_DB' AND SCHEMA_NAME = 'OPERATIONS'
ORDER BY SCHEDULED_TIME DESC;

SHOW TASKS LIKE 'TSK_SAMPLE_ORDERS_PIPE' IN SCHEMA INGEST_DB.OPERATIONS;
```

`CONDITION_QUERY_ID` and `ACTION_QUERY_ID` identify the **alert's** SQL, not the Snowpipe file load. Snowpipe's `COPY_HISTORY` does not expose a `QUERY_ID`, and Snowpipe error-table rows have `QUERY_ID = NULL`. Correlate by full pipe identity, exact file key, batch ID and time. A reconciler Task's query ID identifies its `CALL`, not a Snowpipe file's internal operation. See [`NOTIFICATION_HISTORY`](https://docs.snowflake.com/en/sql-reference/functions/notification_history) for notification attempts and use an external heartbeat to page if the sampler, alert or Snowflake account is unavailable.

#### 7.4.6 Actual file evidence, errors and latency

Start with the exact manifest keys and persisted outcomes, then check recent history for **the configured pipe**. Replace the pipe name for Azure. This query uses exact equality, as does §6.2; verify `FILE_NAME` versus your verifier's keys first.

```sql
SET SNOWPIPE_BATCH = 'orders-0042';

SELECT FILE_KEY, EXPECTED_ROW_COUNT, SNOWFLAKE_STATUS, LOADED_ROWS, LAST_LOAD_TIME
FROM INGEST_DB.OPERATIONS.DELIVERY_FILE
WHERE DATASET = 'ORDERS' AND BATCH_ID = $SNOWPIPE_BATCH
ORDER BY FILE_KEY;

WITH history AS (
  SELECT * FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.COPY_HISTORY(
    TABLE_NAME => 'INGEST_DB.RAW.RAW_ORDERS_PIPE',
    START_TIME => DATEADD('day', -7, CURRENT_TIMESTAMP()),
    PIPE_NAME => 'INGEST_DB.RAW.ORDERS_S3_PIPE'
  ))
)
SELECT F.FILE_KEY, F.EXPECTED_ROW_COUNT, H.STATUS, H.ROW_COUNT, H.ROW_PARSED,
       H.ERROR_COUNT, H.PIPE_RECEIVED_TIME, H.LAST_LOAD_TIME, H.FIRST_ERROR_MESSAGE,
       DATEDIFF('second', H.PIPE_RECEIVED_TIME, H.LAST_LOAD_TIME) AS RECEIVED_TO_LOAD_SECONDS
FROM INGEST_DB.OPERATIONS.DELIVERY_FILE F
LEFT JOIN history H ON H.FILE_NAME = F.FILE_KEY
WHERE F.DATASET = 'ORDERS' AND F.BATCH_ID = $SNOWPIPE_BATCH
ORDER BY F.FILE_KEY, H.LAST_LOAD_TIME;
```

The investigating role needs database/schema `USAGE`, a privilege on the target table, and `MONITOR` on the pipe to see its identity. Multiple history records for one key are ambiguous, not an instruction to sum them; the §6.2 reconciler holds release. No history row may indicate a missing event, wrong path/permissions, a still-pending load, insufficient visibility, or expired/removed history—not necessarily that zero rows landed. `COPY_HISTORY` has a 14-day Information Schema window; Snowpipe can load **before** verification, so verify that the lookback covers the earliest expected object. Snapshot sufficient per-file evidence and alert if the snapshot/reconciler is behind; Account Usage provides longer history but has reporting latency and is not the real-time paging source.

```sql
-- Receipt-to-final-load SLI for the last 24 hours of completed successful files.
-- One history row per file in this window; ambiguous duplicates are excluded and counted.
WITH history AS (
  SELECT FILE_NAME, STATUS, PIPE_RECEIVED_TIME, LAST_LOAD_TIME,
         COUNT(*) OVER (PARTITION BY FILE_NAME) AS HISTORY_ROWS
  FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.COPY_HISTORY(
    TABLE_NAME => 'INGEST_DB.RAW.RAW_ORDERS_PIPE',
    START_TIME => DATEADD('hour', -24, CURRENT_TIMESTAMP()),
    PIPE_NAME => 'INGEST_DB.RAW.ORDERS_S3_PIPE'
  ))
), measured AS (
  SELECT DATEDIFF('second', PIPE_RECEIVED_TIME, LAST_LOAD_TIME) AS LOAD_SECONDS
  FROM history
  WHERE HISTORY_ROWS = 1 AND STATUS = 'Loaded'
    AND PIPE_RECEIVED_TIME IS NOT NULL AND LAST_LOAD_TIME >= PIPE_RECEIVED_TIME
)
SELECT COUNT(*) AS MEASURED_FILES,
       PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY LOAD_SECONDS) AS P95_RECEIVED_TO_LOAD_SECONDS
FROM measured;
```

The p95 has no value when there are no measured files and excludes failures, missing files and ambiguous repeats. Count those separately; this is a latency distribution, **not** a completeness SLO. For exact Snowflake receive/ingest event timestamps use [`file_lifecycle` events](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-monitor-events) at `DEBUG`, which incurs per-file telemetry cost. For true object-event-to-load, capture the provider's event timestamp and stable object key/version from an **independent fan-out subscriber**, then join it to the correct pipe's confirmed file record. Deduplicate at-least-once events; don't steal messages from the queue Snowflake consumes, and never assume the producer's business event time is the object-created timestamp.

When table error logging was enabled **before** the load, inspect Snowpipe rejects using the pipe and file, not query ID. The role needs target ownership or both `SELECT` and `SELECT ERROR TABLE` on the target; source records and error text can bypass masking.

```sql
SELECT TIMESTAMP, ERROR_CODE,
       ERROR_METADATA:details:pipe_name::STRING AS PIPE_FQN,
       ERROR_METADATA:details:file_name::STRING AS FILE_NAME,
       ERROR_METADATA:details:row_number::NUMBER AS RECORD_NUMBER,
       ERROR_METADATA:error_message::STRING AS ERROR_MESSAGE,
       ERROR_DATA
FROM ERROR_TABLE(INGEST_DB.RAW.RAW_ORDERS_PIPE)
WHERE ERROR_METADATA:service::STRING = 'snowpipe'
  AND ERROR_METADATA:details:pipe_name::STRING = 'INGEST_DB.RAW.ORDERS_S3_PIPE'
ORDER BY TIMESTAMP DESC;
```

Do not use a recent `TIMESTAMP` predicate as the Snowpipe error-table watermark: Snowflake documents that the row timestamp can predate when the error was recorded. Filter by pipe and, for an investigation, exact file key; use a stream on a view of the error table or a durable incident ledger to identify new errors. This query intentionally omits a time filter. The error table is sensitive and its `ERROR_DATA` can contain the rejected source record.

#### 7.4.7 Batch SLIs, source lateness and release

The following query uses the independently expected slot as denominator. Both time windows are checked against **their own** deadlines, so a not-yet-due release is not counted as a failure. `VERIFIED_AT`, `RECONCILED_AT`, and `RELEASED_AT` must preserve the **first** successful time for the original batch; if your recovery process rewrites them, capture immutable transitions separately.

```sql
WITH due AS (
  SELECT VERIFY_DUE_AT BETWEEN DATEADD('day', -30, CURRENT_TIMESTAMP())
                           AND CURRENT_TIMESTAMP() AS VERIFY_DUE,
         RELEASE_DUE_AT BETWEEN DATEADD('day', -30, CURRENT_TIMESTAMP())
                            AND CURRENT_TIMESTAMP() AS RELEASE_DUE,
         VERIFIED_AT <= VERIFY_DUE_AT AS VERIFIED_ON_TIME,
         RELEASE_STATUS = 'RELEASED' AND LOAD_STATUS = 'LOAD_RECONCILED'
           AND RELEASED_AT <= RELEASE_DUE_AT AS RELEASED_ON_TIME
  FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_BATCH_HEALTH
)
SELECT COUNT(IFF(VERIFY_DUE, 1, NULL)) AS VERIFY_SLOTS,
       COUNT(IFF(VERIFY_DUE AND VERIFIED_ON_TIME, 1, NULL))
         / NULLIF(COUNT(IFF(VERIFY_DUE, 1, NULL)), 0) AS VERIFIED_ON_TIME_RATIO,
       COUNT(IFF(RELEASE_DUE, 1, NULL)) AS RELEASE_SLOTS,
       COUNT(IFF(RELEASE_DUE AND RELEASED_ON_TIME, 1, NULL))
         / NULLIF(COUNT(IFF(RELEASE_DUE, 1, NULL)), 0) AS RELEASED_ON_TIME_RATIO
FROM due;

SELECT DATASET, BATCH_ID, VERIFIED_AT, RECONCILED_AT, RELEASED_AT,
       DATEDIFF('second', VERIFIED_AT, RECONCILED_AT) AS VERIFY_TO_RECONCILE_SECONDS,
       DATEDIFF('second', RECONCILED_AT, RELEASED_AT) AS RECONCILE_TO_RELEASE_SECONDS
FROM INGEST_DB.OPERATIONS.V_SNOWPIPE_ORDERS_BATCH_HEALTH
WHERE VERIFIED_AT >= DATEADD('day', -7, CURRENT_TIMESTAMP())
ORDER BY VERIFIED_AT DESC;
```

Missing timestamps remain `NULL`, not zero. Check out-of-order timestamps as telemetry defects. For ongoing incidents, use the health view's waiting ages rather than the completed-only latency query. The §6.2 reconciler preserves `RECONCILED_AT` when retrying a failed release-marker write, but later state corrections can still clear or alter current-state timestamps. Persist immutable transition events before using them for a strict historical SLO.

#### 7.4.8 Cloud notification errors and cost

**Azure Event Grid → Storage Queue.** Monitor the actual Event Grid system topic/subscription and queue separately. Azure Monitor exposes [`DeliveryAttemptFailCount` and `DeadLetteredCount`](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-eventgrid-systemtopics-metrics) with an event-subscription dimension; use the resource type for the subscription actually deployed. A delivery attempt failure can be retried successfully, whereas a dead-lettered event needs investigation and controlled recovery. Configure and test a dead-letter destination and its permissions. On the Snowflake side, `channelErrorMessage` indicates inability to read the Azure queue; check the queue integration, identity, network and role assignments. Use cloud queue metrics where available, but don't equate them with the pipe's `pendingFileCount`.

**S3 → Snowflake-managed SQS.** Snowflake's notification-channel error event is not available for S3, and the managed queue belongs to Snowflake; do not assume your AWS account can query or consume it. Inspect the configured S3 event prefix, object-created event types and `DESC PIPE` notification channel, plus any SNS/EventBridge fan-out and delivery metrics under **your** account's control. Use an end-to-end canary and the independent expected-delivery deadline to detect silent loss. Where you own an intermediate SNS/SQS/DLQ, monitor its delivery failures, visible messages and oldest-message age; establish which hop each metric covers.

For push-style file failure notifications, configure a separate outbound `ERROR_INTEGRATION` for the deployment cloud and set it on the pipe, not on the inbound Azure queue integration. With the orders pipe's `ON_ERROR = CONTINUE`, this native message is sent only when **no rows from the file load**; partial rejects are surfaced by the error-table alert in §7.4.5. Snowflake supports at-least-once delivery: deduplicate at the consumer and use a DLQ.

Choose the service based on the cloud hosting the Snowflake account, then follow the matching provider setup:

| Snowflake account cloud | Create the destination | Authorize Snowflake |
| --- | --- | --- |
| AWS | SNS **Standard** topic, preferably in the same region. FIFO topics are not supported. | IAM role policy grants only `sns:Publish` on this topic. After creating the integration, update the role trust using its exact `SF_AWS_IAM_USER_ARN` and `SF_AWS_EXTERNAL_ID` from `DESC NOTIFICATION INTEGRATION`. |
| Azure | Event Grid **custom topic** and a subscription/consumer. This is not the inbound Blob Storage Queue. | Create the integration, open `AZURE_CONSENT_URL`, then grant the Snowflake service principal `EventGrid Data Sender` on the topic. |

Create only the provider-specific integration. Substitute actual resource identifiers; do not copy placeholder ARNs, endpoints, or tenant IDs into production:

**AWS account example:**

```sql
-- Create the SNS topic and narrowly scoped IAM role in AWS first.
USE ROLE ACCOUNTADMIN;
CREATE NOTIFICATION INTEGRATION SNOWPIPE_ERRORS_OUT
  ENABLED = TRUE
  DIRECTION = OUTBOUND
  TYPE = QUEUE
  NOTIFICATION_PROVIDER = AWS_SNS
  AWS_SNS_TOPIC_ARN = 'arn:aws:sns:<region>:<account-id>:<standard-topic>'
  AWS_SNS_ROLE_ARN = 'arn:aws:iam::<account-id>:role/<snowflake-publisher-role>';

DESC NOTIFICATION INTEGRATION SNOWPIPE_ERRORS_OUT;
-- Apply SF_AWS_IAM_USER_ARN and SF_AWS_EXTERNAL_ID from DESC to the IAM role trust policy.
-- Trust action: sts:AssumeRole; require the exact sts:ExternalId.
```

**Azure account alternative:**

```sql
-- Create a custom Event Grid topic in Azure first.
CREATE NOTIFICATION INTEGRATION SNOWPIPE_ERRORS_OUT
  ENABLED = TRUE
  DIRECTION = OUTBOUND
  TYPE = QUEUE
  NOTIFICATION_PROVIDER = AZURE_EVENT_GRID
  AZURE_EVENT_GRID_TOPIC_ENDPOINT =
    'https://<topic>.<region>.eventgrid.azure.net/api/events'
  AZURE_TENANT_ID = '<tenant-id>';

DESC NOTIFICATION INTEGRATION SNOWPIPE_ERRORS_OUT;
-- Complete the displayed AZURE_CONSENT_URL flow and grant EventGrid Data Sender on the topic.
```

The AWS and Azure `CREATE` statements are **alternatives**, not commands to run together; use a uniquely named integration if both provider configurations coexist in a lab. Creating the integration requires the account privilege documented by Snowflake. Then bind the selected integration to the one active orders pipe:

```sql
-- Run the GRANT as an integration owner/admin; run ALTER as the pipe owner.
GRANT USAGE ON INTEGRATION SNOWPIPE_ERRORS_OUT TO ROLE ORDERS_PIPE_OWNER;
USE ROLE ORDERS_PIPE_OWNER;
ALTER PIPE INGEST_DB.RAW.ORDERS_S3_PIPE SET ERROR_INTEGRATION = SNOWPIPE_ERRORS_OUT;
```

For Azure, alter `ORDERS_AZURE_PIPE` instead. Keep `USAGE` on the outbound integration granted to the pipe owner. A successful `SYSTEM$SEND_SNOWFLAKE_NOTIFICATION` test checks Snowflake-to-provider publishing only; verify receipt at the actual SNS subscription/Event Grid consumer as well. Snowflake's [`NOTIFICATION_HISTORY`](https://docs.snowflake.com/en/sql-reference/functions/notification_history) reports delivery attempts:

The Snowpipe payload identifies the pipe/table and lists one or more failed files with the **first error per file**. The cloud provider may wrap the Snowflake JSON in its own envelope; unwrap that envelope before parsing the Snowflake payload. For SNS Standard, the Snowflake JSON is normally a string in the SNS `Message` field.

```json
{
  "version": "1.0",
  "messageId": "example-message-id",
  "messageType": "INGEST_FAILED_FILE",
  "timestamp": "2026-12-23T17:40:00Z",
  "accountName": "AB12345",
  "pipeName": "INGEST_DB.RAW.ORDERS_S3_PIPE",
  "tableName": "INGEST_DB.RAW.RAW_ORDERS_PIPE",
  "stageLocation": "s3://orders-bucket/raw/",
  "messages": [
    {
      "fileName": "orders/orders-0042/orders.jsonl.gz",
      "firstError": "Example parse error; actual text depends on the file"
    }
  ]
}
```

One notification can include multiple files. Delivery is at least once, so deduplicate by `messageId`; don't assume Snowflake history's `ID` is the same value. `firstError` may contain source values: keep it in a restricted incident context and sanitize before forwarding to chat/pager.

```sql
SELECT CREATED, PROCESSED, MESSAGE_SOURCE, MESSAGE_SOURCE_INFO,
       INTEGRATION_NAME, STATUS, ERROR_MESSAGE
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.NOTIFICATION_HISTORY(
  INTEGRATION_NAME => 'SNOWPIPE_ERRORS_OUT',
  START_TIME => DATEADD('hour', -2, CURRENT_TIMESTAMP()),
  RESULT_LIMIT => 1000
))
WHERE MESSAGE_SOURCE = 'SNOWPIPE'
ORDER BY CREATED DESC, PROCESSED DESC;
```

`SUCCESS` means Snowflake published to the cloud topic, not that your downstream consumer processed the message. `FAILURE`/`RETRIABLE_FAILURE` require checking the provider, role trust/consent and topic; correlate by pipe and exact file, and deduplicate consumer deliveries with the payload `messageId`. This signal reports only qualifying failed files; it does not prove a missing object notification or a partial `CONTINUE` load. Snowflake event-table alerts are an alternative/complement: `SNOWPIPE_PIPE_ERROR` requires event logging at `ERROR` or `WARN`; the Azure/GCS channel-error template requires account-level logging. Account-level logging affects other services and has cost. `DEBUG`/`TRACE` add per-file/per-notification telemetry. Check the [current template requirements and limits](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-alerts) before rollout.

```sql
-- Cost analysis, not a low-latency incident signal; Account Usage can lag.
SELECT PIPE_NAME, DATE_TRUNC('day', START_TIME) AS USAGE_DAY,
       SUM(CREDITS_USED) AS CREDITS,
       SUM(BYTES_INSERTED) AS BYTES_INSERTED,
       SUM(FILES_INSERTED::NUMBER) AS FILES_INSERTED
FROM SNOWFLAKE.ACCOUNT_USAGE.PIPE_USAGE_HISTORY
WHERE START_TIME >= DATEADD('day', -30, CURRENT_TIMESTAMP())
  AND PIPE_NAME = 'INGEST_DB.RAW.ORDERS_S3_PIPE'
GROUP BY PIPE_NAME, DATE_TRUNC('day', START_TIME)
ORDER BY USAGE_DAY DESC;
```

Confirm the exact `PIPE_NAME` representation in your account before filtering; use the pipe ID to disambiguate a recreated pipe. The view can lag up to three hours and includes serverless Snowpipe compute, not the complete cloud bill. Budget separately for task/alert warehouse or serverless credits, event-table storage, provider notification/queue/request charges, storage and retention. A separate frequently resumed warehouse may incur minimum billing on each resume; benchmark sampling cadence and batch monitoring queries. Define retention and an approved lifecycle for status snapshots, source files, quarantine and audit evidence.

#### 7.4.9 Failure drills and first actions

Run these against disposable resources and immutable test keys. `EXECUTE ALERT INGEST_DB.OPERATIONS.ALRT_SNOWPIPE_ORDERS;` evaluates the alert; check `ALERT_HISTORY`, notification history **and the actual recipient**.

| Drill | Expected observation and safe response |
| --- | --- |
| `monitor-missing-001` has no verifier row | `DELIVERY_NOT_VERIFIED`, consumer overdue, alert includes its batch ID even when `pendingFileCount = 0` and the pipe is `RUNNING`. Check source schedule and verifier logs first. |
| Three expected keys, only two loaded | The view shows `2/3` confirmations; the third stays unknown and downstream remains blocked. Inspect the exact object, event path, pipe history and cloud delivery before targeted recovery. |
| New partial orders file with `CONTINUE` | `COPY_HISTORY` shows `Partially loaded`; row alert fires from the error table, native file notification is not expected, and reconciler holds the batch. Correct/re-publish through the source-owned replacement-batch procedure in §9.3. |
| New orders file with zero rows loaded | `COPY_HISTORY` shows `Load failed`; outbound error notification can fire and the batch reconciler holds release. Correlate SNS/Event Grid and error-table evidence into one incident. |
| Pause the pipe / break queue access in a disposable environment | Status shows paused/stalled or channel error; backlog can grow. Restore permissions/resume only after reviewing age and retention; do not assume all older events survived. |
| Load all files before `VERIFIED` | Raw rows can exist while release stays blocked. Register verification only after the independent manifest check; reconcile the **existing** loads without replay. |
| Stop sampler or disable the alert | Snowflake-side view eventually shows `SAMPLER_STALE` only if the alert still runs. Verify an external watchdog pages on a missing heartbeat even when the entire account is unreachable. |
| Load arrives after deadline | Original missed SLO stays missed. Confirm file/row evidence and release, then close the incident; never reload with `FORCE` just to make the alert clear. |

For the lab, suspend `ALRT_SNOWPIPE_ORDERS` and `TSK_SAMPLE_ORDERS_PIPE` after testing. Do not remove production evidence or source objects merely to stop alerts.

## 8. Recovery and backfill

### 8.1 Missed files within the notification recovery window

Pause/migration recovery needs the documented limits. `ALTER PIPE ... REFRESH` queues eligible **recent** files that the pipe has not already loaded; it is not an unlimited historical bucket scan and not a verifier.

```sql
ALTER PIPE INGEST_DB.RAW.ORDERS_S3_PIPE REFRESH;
-- Or restrict to a specific known path:
ALTER PIPE INGEST_DB.RAW.ORDERS_S3_PIPE
  REFRESH PREFIX = 'orders/batch-001/';
```

Verify current exact `ALTER PIPE` syntax and restrictions before use; Snowflake's refresh horizon is limited (documented as seven days), while paused-queue event retention is a separate limit (commonly up to 14 days). A pipe paused beyond its queue retention can become stale; follow the documented force-resume/reconciliation procedure rather than assuming pending count is complete.

### 8.2 Older files or intentional replay

Use an explicit `COPY INTO` batch backfill or a new isolated stage/path and target; never change the production pipe's root to make it read arbitrary history. `COPY INTO` and Snowpipe have separate load-history interactions; check whether a file is already loaded before forcing it. A replay uses a new replay ID and a deduplication/merge contract downstream.

```text
1. Confirm the verifier's original manifest and exact file keys.
2. Confirm whether each file is loaded, failed, skipped, or absent in load history.
3. Restore archived source objects if required; don't assume listability means readable.
4. Load only the unresolved set into an isolated replay target with a recorded replay_id.
5. Compare row identities/counts/checksums and reconcile.
6. Merge/promote idempotently; never use FORCE on the live target as routine retry.
```

### 8.3 Change a pipe safely

`ALTER PIPE` can pause/resume and adjust supported metadata; changing the `COPY` statement or core notification settings may require recreating the pipe. A new pipe has different metadata and may re-queue files. Before replacement: pause/drain, record last ingested path/time and channel, reconcile history, deploy with a `MODIFIED_AFTER`/scope boundary where applicable, then test and resume. Ensure no overlapping pipe remains active. See [Manage Snowpipe](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-manage).

## 9. `ON_ERROR`, error tables and what is actually guaranteed

This guide uses **one orders pipe** with `ON_ERROR = CONTINUE`, table error logging, a native cloud notification integration, and an error-table alert. These are complementary mechanisms: the pipe can load valid rows; the cloud message reports a file only when **zero** rows load; the error table records supported rejected rows; the alert makes partial rejects visible; and the §6.2 reconciler blocks publication until the manifest is fully satisfied.

| Orders outcome with `CONTINUE` | What happens in the one pipe | Evidence and signal | Release decision |
| --- | --- | --- | --- |
| 100 valid rows | All 100 load | `COPY_HISTORY = Loaded`; no error-table rows or error notification | Reconcile file keys and row counts; release if the whole batch matches |
| 99 valid rows, 1 rejected | 99 load; rejected row is recorded when supported logging is active | `COPY_HISTORY = Partially loaded`; error table + scheduled error alert. **No native file error notification** | Block the original batch |
| Every row rejected / no row can be loaded | No rows load | `COPY_HISTORY = Load failed`; native `ERROR_INTEGRATION` notification can be sent, plus error-table evidence when supported | Block the original batch |
| File cannot be read, is absent, or never reaches Snowpipe | No successful row load; an unreadable/missing file may be `Load failed`, but a never-delivered file has no load attempt | `COPY_HISTORY` for attempted files; expected-file verifier, pipe status, and storage/event diagnostics for missing delivery | Block until the source and delivery evidence reconcile |
| Pipe or notification transport is broken | May prevent files from being attempted or messages from reaching a consumer | `SYSTEM$PIPE_STATUS`, alert history, `NOTIFICATION_HISTORY`, cloud/provider metrics and independent canary | Block; restore transport and reconcile before recovery |

`ERROR_LOGGING = TRUE` is required for rejected source-row details. It supports CSV, JSON, and Parquet record errors; it does not turn every file/pipe/transport problem into a row error. Error data and messages may contain sensitive values, so apply least-privilege access and an approved retention policy.

### 9.1 Understand the two notification paths

```text
S3 / Azure object event ──inbound──> Snowpipe ──> raw orders
                                           │
          zero rows loaded: file error ────┴──> outbound SNS / Event Grid
          some rows rejected: ERROR_TABLE ─────> Snowflake Alert / incident inbox
```

The inbound event announces a new object; the outbound `ERROR_INTEGRATION` reports a failed file. They are different integrations and different conditions. In this guide, configure the outbound integration from §7.4.8 on the active orders pipe (`ORDERS_S3_PIPE` **or** `ORDERS_AZURE_PIPE`). `ERROR_INTEGRATION` works with the provider for the cloud hosting the Snowflake account: AWS SNS Standard topic, Azure Event Grid custom topic, or GCP Pub/Sub. The input files can be stored in another supported cloud.

With `CONTINUE`, Snowpipe sends the native file error notification only when no rows from the file load. Thus the one pipe covers:

1. **Whole-file failure:** native cloud message (and error-table evidence when row logging can capture the errors).
2. **Partial row rejection:** error table plus an alert/stream consumer; it is not a native file error notification.
3. **Missing file or stalled pipe:** independent expected-delivery and pipe-health monitoring; neither of the two error paths alone detects every such failure.

At-least-once notification delivery means consumers deduplicate by Snowflake's `messageId`. The same fully failed file might also create error-table rows, so route both signals to one incident using dataset, pipe, exact file key and batch ID rather than opening duplicate incidents. Do not place the rejected source record or raw error text in SNS, email, Slack or a pager.

### 9.2 Inspect rejected rows for the existing orders pipe

The target was created with error logging enabled in §3.1. Confirm the setting and query the table function; use the fully qualified pipe name and avoid a time-only filter for Snowpipe errors:

```sql
SELECT
    TIMESTAMP,
    ERROR_METADATA:details:pipe_name::STRING AS PIPE_NAME,
    ERROR_METADATA:details:file_name::STRING AS FILE_NAME,
    ERROR_METADATA:details:row_number::NUMBER AS RECORD_NUMBER,
    ERROR_METADATA:details:on_error::STRING AS ON_ERROR_POLICY,
    ERROR_CODE,
    ERROR_METADATA:error_message::STRING AS ERROR_MESSAGE,
    COALESCE(ERROR_DATA:"$1"::STRING, TO_JSON(ERROR_DATA)) AS SOURCE_RECORD
FROM ERROR_TABLE(INGEST_DB.RAW.RAW_ORDERS_PIPE)
WHERE ERROR_METADATA:service::STRING = 'snowpipe'
  AND ERROR_METADATA:details:pipe_name::STRING = 'INGEST_DB.RAW.ORDERS_S3_PIPE'
  AND ERROR_METADATA:details:file_name::STRING =
      'orders/orders-0042/orders.jsonl.gz'
ORDER BY TIMESTAMP DESC;
```

Replace the pipe for Azure and the file key with the exact `FILE_NAME` from `COPY_HISTORY`/the manifest. The error table's Snowpipe `QUERY_ID` is `NULL`; `TIMESTAMP` can be earlier than when the row was recorded, so a recent timestamp predicate can miss a new reject. Fields such as row number, file name, and source record can be absent when Snowflake cannot determine or store them. The JSON source record is usually in `ERROR_DATA:"$1"` even for a transformation, but validate the actual result for this file format.

For a compact file-level view, `COPY_HISTORY` provides `STATUS`, `ROW_COUNT`, `ROW_PARSED`, `ERROR_COUNT` and the first error. For a partial file, compare those values with the manifest's expected row count; don't infer all rejected rows from `FIRST_ERROR_MESSAGE`. `VALIDATE_PIPE_LOAD` does **not** support this example's transformed semi-structured JSON pipe.

To keep one alert for file, batch, pipe and row conditions, §7.4.5 checks the restricted `ERROR_TABLE` for this pipe and sends only a count and runbook pointer. Its example deliberately repeats while error rows remain. For notification-once behavior, create a stream on a view of `ERROR_TABLE`, consume `METADATA$ACTION = 'INSERT'` rows into a durable, access-controlled incident inbox, and alert on unprocessed inbox entries. Do not use a time window as the stream substitute; Snowflake documents a stream-on-view pattern in [Query load errors](https://docs.snowflake.com/en/user-guide/data-load-error-tables-query#label-data-load-error-tables-stream). The inbox/consumer must be idempotent and acknowledge only after durable processing.

### 9.3 Row correction, whole-file recovery and the release gate

The sample reconciler is intentionally fail-closed. `Partially loaded` and `Load failed` become `RECONCILE_REQUIRED`; `V_ORDERS_RELEASED` only exposes files whose status is `Loaded` and whose loaded count matches the manifest. Correcting an error-table row does **not** rewrite Snowpipe's original `COPY_HISTORY` record. Do not manually change `SNOWFLAKE_STATUS` to `Loaded` or create a release marker just to clear an alert.

Recommended source-owned recovery for a batch with a rejected order:

1. Keep the original batch unreleased; capture the exact file, error evidence and source owner in the incident record.
2. Correct the source data and publish a **complete corrected replacement delivery** with immutable object keys and a new batch ID. Keep a durable relation from the replacement batch to the superseded batch in the source/operations audit ledger.
3. Register and verify that replacement batch against its own manifest, then let the **same active orders pipe** load it. Do not add an overlapping pipe, overwrite an already processed key, or replay the complete file into the original batch.
4. Wait for the normal file/row reconciliation and downstream release gate on the replacement batch. Only after it is released, supersede the old expected slot with an audited update; retain the original failed/partial evidence and original SLO miss:

   ```sql
   SET ORIGINAL_BATCH = 'orders-0042';
   SET REPLACEMENT_BATCH = 'orders-0042-correction-01';

   UPDATE INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY E
      SET SUPERSEDED_BY_BATCH_ID = $REPLACEMENT_BATCH,
          SUPERSEDED_AT = CURRENT_TIMESTAMP(),
          SUPERSESSION_REASON = 'Complete corrected replacement batch released',
          SUPERSESSION_APPROVED_BY = CURRENT_USER()
    WHERE E.DATASET = 'ORDERS'
      AND E.BATCH_ID = $ORIGINAL_BATCH
      AND E.SUPERSEDED_BY_BATCH_ID IS NULL
      AND EXISTS (
        SELECT 1
          FROM INGEST_DB.OPERATIONS.DELIVERY_BATCH D
          JOIN INGEST_DB.OPERATIONS.BATCH_RELEASE R
            ON R.DATASET = D.DATASET AND R.BATCH_ID = D.BATCH_ID
           AND R.RELEASE_STATUS = 'RELEASED'
         WHERE D.DATASET = E.DATASET
           AND D.BATCH_ID = $REPLACEMENT_BATCH
           AND D.DELIVERY_STATUS = 'VERIFIED'
           AND D.LOAD_STATUS = 'LOAD_RECONCILED'
      );
   ```

   Enforce one row per expected `(DATASET, BATCH_ID)` in the schedule writer and confirm exactly one row was updated. This suppresses ongoing paging for the superseded incident; it does **not** count the old batch as released or remove its missed deadline from SLO reporting.

This strategy resends the full corrected business batch under a new key/batch, not just the rejected row, so no unsupported assumption is made about the source record's business key or idempotency. If the source can only resend rejected rows, design an explicit row-remediation ledger with a stable order key, corrected-row validation, idempotent `MERGE`, and an audited reconciliation rule before allowing such repairs to satisfy the release gate. Directly inserting from `ERROR_TABLE` is not a safe generic recipe: malformed data may need business correction, and naïvely replaying valid rows creates duplicates.

If business requirements explicitly allow partial acceptance, that is a different contract: change the verifier's expected accepted-row policy and downstream quality rules, record rejected-row disposition, and make the release view expose only the approved rows. Do not silently weaken the existing expected-row-count gate.

### 9.4 Test both paths in a disposable environment

Use immutable test keys and a test batch; do not run these drills against production orders.

First smoke-test only the outbound integration. It must arrive at the actual consumer; an accepted/enqueued result is not proof of downstream processing:

```sql
CALL SYSTEM$SEND_SNOWFLAKE_NOTIFICATION(
  SNOWFLAKE.NOTIFICATION.APPLICATION_JSON(
    '{"test":"orders-file-error-outbound","batch_id":"notification-smoke"}'
  ),
  SNOWFLAKE.NOTIFICATION.INTEGRATION('SNOWPIPE_ERRORS_OUT')
);
```

This row appears in `NOTIFICATION_HISTORY` with `MESSAGE_SOURCE = 'STORED_PROCEDURE'`, not `SNOWPIPE`. Then perform the actual Snowpipe file test below.

**Partial-row test:** publish a valid gzip JSONL file containing at least one valid record and one supported malformed record. With `ERROR_LOGGING = TRUE` and `ON_ERROR = CONTINUE`, verify:

- `COPY_HISTORY` reports `Partially loaded`, with the loaded and parsed/error counts available.
- The valid row appears in `RAW_ORDERS_PIPE`; the rejected record is available from `ERROR_TABLE` when Snowflake can capture it.
- The row-error alert/incident inbox fires, but native `INGEST_FAILED_FILE` notification is **not** expected for this file.
- The batch remains `RECONCILE_REQUIRED`; `V_ORDERS_RELEASED` exposes no rows from that unreconciled batch.

**Whole-file test:** publish a valid gzip container whose records all fail parsing/validation (or a file Snowpipe cannot read). Verify `Load failed` and the native outbound notification at the configured SNS/Event Grid consumer. Also inspect `NOTIFICATION_HISTORY`; a successful Snowflake publish to the provider does not prove the final consumer processed it. Error-table rows may provide additional evidence but are not guaranteed for file-level failures that prevent record parsing.

For both tests, use the exact keys from the manifest and inspect the pipe-filtered `COPY_HISTORY`, `ERROR_TABLE`, `NOTIFICATION_HISTORY`, alert history, and actual recipient/inbox. A successful `SYSTEM$SEND_SNOWFLAKE_NOTIFICATION` smoke test proves only the outbound transport; it does not test Snowpipe's failure detection or the row-error alert.

### 9.5 Choose a policy and migrate an existing pipe safely

| Policy | File containing some bad rows | Native failed-file notification | Row evidence | Fit |
| --- | --- | --- | --- | --- |
| `SKIP_FILE` | Loads no rows from that file | Sent for the failed file | One file-level error when error logging is enabled | Atomic file acceptance; simpler release semantics |
| `CONTINUE` (orders example) | Loads valid rows; rejects bad rows | Sent only if zero rows load | Each supported rejected row with error logging | Partial landing is acceptable internally, but downstream must be gated and rows remediated |
| `SKIP_FILE_<n>` / percentage | Depends on the configured threshold | Only when the file reaches its failure threshold | Error logging does not support these threshold options consistently | Use only with a quantified error budget and dedicated tests |

Keep `SKIP_FILE` when no part of a file may enter the target. Choose `CONTINUE` only when partial raw landing is acceptable and there is an owner, row-level alert, remediation process and strict release gate. `ABORT_STATEMENT` is the bulk `COPY INTO` default, not the Snowpipe policy to paste into this pipe.

Changing an existing pipe's `ON_ERROR` requires **recreating the pipe**; it is not an `ALTER PIPE ... SET ON_ERROR`. Before migrating the current `SKIP_FILE` deployment:

1. Enable `ERROR_LOGGING` on the target, review sensitive-data access/retention, and wait for logging to become active.
2. Deploy and test the row alert/incident route and outbound file-error integration. Confirm the expected manifest keys, pipe owner grants, stage/file format, event destination and current load-history boundary.
3. Follow Snowflake's complete [safe pipe recreation procedure](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-manage#label-snowpipe-manage-recreate-steps) for pausing/draining and replacing the pipe. Do not create a second active pipe over the same prefix, and do not improvise `DROP`/`CREATE` or a `MODIFIED_AFTER` boundary without reconciling in-flight and already loaded files.
4. Set `ON_ERROR = CONTINUE` in the replacement `COPY`, retain the existing correct inbound setup, then restore/verify outbound `ERROR_INTEGRATION` if needed. `ERROR_INTEGRATION` can be added or changed with `ALTER PIPE`; the `COPY` policy cannot.
5. Prove one valid file, one partial file and one zero-row failed file in a disposable path. Verify `COPY_HISTORY`, error logging, both alert routes, no duplicate loads and the batch release block before production cutover.

Snowpipe load history and the error table serve different purposes: file outcome/history is not a row-level reject ledger; the error table is not a delivery manifest; neither replaces the independent completeness verifier.

## 10. Architecture alternatives in short

| Tool / architecture | Steps | Fit |
| --- | --- | --- |
| Snowpipe auto-ingest | Storage event → provider queue → pipe's fixed `COPY` → raw; verifier/reconciler gates downstream | File-level micro-batches on Azure/S3/GCS |
| Snowpipe REST API (`AUTO_INGEST = FALSE`) | External scheduler posts exact file names with idempotent submission; monitor pipe status/history | Producer/orchestrator controls discovery; no cloud event setup |
| Scheduled `COPY INTO` | Task/ADF/Airflow discovers `VERIFIED` batch; exact file list; reconcile | Whole-batch validation before any load, larger scheduled batches |
| [Snowpipe Streaming](08_snowpipe_streaming.md) | Application client writes rows through streaming channels; Named Channels support offset-based recovery | Lower-latency row ingestion; different client/checkpoint/ordering model |
| External ELT connector | Connector handles source extraction, file publication and/or Snowflake load | Managed SaaS fits governance/support and budget; verify delivery/replay semantics |

Do not use event notifications as a replacement for the producer manifest if consumers need whole-batch completeness. Do not choose Snowpipe solely because it is “real time”; compare latency, file size/count, event infrastructure, error semantics, compute cost and downstream consistency.

## 11. Completion checklist

- [ ] For both S3 and Azure, prove a newly finalized object triggers a load without manual `COPY`.
- [ ] Demonstrate `orders` and `customers` on a group stage with two non-overlapping pipes and separate formats/targets.
- [ ] Publish three order partitions one at a time and observe Snowpipe loading before the manifest; ensure downstream remains unreleased until verifier + load reconciliation succeed.
- [ ] Exercise queue permission failure, invalid event prefix, malformed file, partial `CONTINUE`, paused/stale pipe and missed-event backfill.
- [ ] Track `SYSTEM$PIPE_STATUS`, `COPY_HISTORY`, verifier ledger and error evidence together.
- [ ] Register future expected slots independently, test a silent delivery and partial batch, verify alert routing and externally monitor the monitor.
- [ ] Test cloud notification errors, pending-file age conversion, first-transition timestamps and alert cost/retention with the chosen provider.
- [ ] Show safe recovery without `FORCE`, arbitrary root scans, or deleting source files.
- [ ] Verify privileges, provider configuration, region, costs, notification schema and current command syntax in an isolated live environment.

**Verification boundary:** code here is a production-oriented template; event configuration and Snowflake DDL were checked against current official docs but not executed against live cloud/Snowflake accounts in this workspace.

## References

- Snowflake: [Snowpipe auto-ingest overview](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto), [S3 auto-ingest](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-s3), [Azure auto-ingest](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto-azure).
- Snowflake: [`CREATE PIPE`](https://docs.snowflake.com/en/sql-reference/sql/create-pipe), [`SYSTEM$PIPE_STATUS`](https://docs.snowflake.com/en/sql-reference/functions/system_pipe_status), [`COPY_HISTORY`](https://docs.snowflake.com/en/sql-reference/functions/copy_history), [`VALIDATE_PIPE_LOAD`](https://docs.snowflake.com/en/sql-reference/functions/validate_pipe_load), [Snowpipe error notifications](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-errors), [AWS SNS outbound integration](https://docs.snowflake.com/en/user-guide/notifications/creating-notification-integration-amazon-sns), [Azure Event Grid outbound integration](https://docs.snowflake.com/en/user-guide/notifications/creating-notification-integration-azure-event-grid), [error logging for file loads](https://docs.snowflake.com/en/user-guide/data-load-error-tables), [querying errors and alerting](https://docs.snowflake.com/en/user-guide/data-load-error-tables-query), [updating an existing pipe for error logging](https://docs.snowflake.com/en/user-guide/data-load-error-tables-pipes), [Manage Snowpipe](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-manage), [Snowpipe alerts](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-alerts), [Snowpipe event logging](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-monitor-events), [pipe usage](https://docs.snowflake.com/en/sql-reference/account-usage/pipe_usage_history), [notification history](https://docs.snowflake.com/en/sql-reference/functions/notification_history).
- Related guides: [Stage: S3, Azure, internal and group stages](04_stage_and_storage_integration.md), [file formats](05_file_formats_and_parsing.md), [`COPY INTO`](06_copy_into_batch_loading.md), [late data and replay](02_late_data_corrections_and_replay.md).
