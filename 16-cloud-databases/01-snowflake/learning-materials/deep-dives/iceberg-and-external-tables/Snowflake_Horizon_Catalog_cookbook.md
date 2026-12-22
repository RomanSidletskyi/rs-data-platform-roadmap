# Snowflake Horizon Catalog Cookbook

**Goal:** Snowflake publishes `CURATED.SALES.ORDERS`; Spark and Trino query the same Iceberg table without a file export or a second catalog. Snowflake is the only writer in this lab. The external service role gets read access to one table.

## 1. How the Direct Read Works

```mermaid
sequenceDiagram
    participant SF as Snowflake publisher
    participant HC as Horizon Iceberg REST Catalog
    participant OS as Cloud object storage
    participant E as Spark or Trino
    SF->>OS: Write data and Iceberg metadata
    SF->>HC: Make committed table state available
    E->>HC: Load table with a Snowflake access token
    HC-->>E: Iceberg metadata and, if requested and supported, storage credentials
    E->>OS: Read manifests and the selected files
    OS-->>E: Return file data
    Note over E: Execute the query on external compute
```

The REST endpoint is `https://<account_identifier>.snowflakecomputing.com/polaris/api/catalog`. `warehouse=CURATED` maps to the Snowflake **database**; `SALES` is the Iceberg namespace; `ORDERS` is the table. `sf_iceberg` in the clients is just a local catalog name. The REST `warehouse` setting is not a virtual warehouse. A Snowflake warehouse runs the publisher's SQL; it does not scan the data for these direct REST reads.

The Snowflake access token authenticates catalog calls. *Vended credentials* are separate, short-lived cloud credentials for file access. Successful metadata lookup does not prove that the engine can read the files. Reading the table's Parquet directory directly is also not equivalent to loading the table: it ignores snapshot membership and delete information.

## 2. Shared Setup: Publish the Table and Grant Read Access

Use a non-production AWS-hosted Snowflake account with Snowflake-managed Iceberg storage and an existing virtual warehouse for the publisher. Use an AWS region reachable from Spark and from the Trino cluster; `us-west-2` in the examples is the lab's storage region. Replace it with the actual region. Prefer placing external compute in the storage region to avoid unnecessary transfer.

These are one-time setup statements. Use a lab publisher role with privileges to create the objects, and select its warehouse before running the inserts. Run the identity and grant statements with an administrator or object owner authorized to perform them.

```sql
CREATE DATABASE IF NOT EXISTS CURATED;
CREATE SCHEMA IF NOT EXISTS CURATED.SALES;

CREATE ICEBERG TABLE CURATED.SALES.ORDERS (
    ORDER_ID LONG NOT NULL,
    ORDER_DATE DATE NOT NULL,
    AMOUNT DECIMAL(12, 2) NOT NULL
)
  CATALOG = 'SNOWFLAKE'
  EXTERNAL_VOLUME = 'SNOWFLAKE_MANAGED'
  ICEBERG_VERSION = 2;

INSERT INTO CURATED.SALES.ORDERS (ORDER_ID, ORDER_DATE, AMOUNT)
VALUES (1001, '2026-01-15'::DATE, 19.90),
       (1002, '2026-01-15'::DATE, 25.00);

SELECT SYSTEM$GET_ICEBERG_TABLE_INFORMATION('CURATED.SALES.ORDERS');
SELECT CURRENT_ORGANIZATION_NAME() || '-' || CURRENT_ACCOUNT_NAME() AS ACCOUNT_ID;
```

Run `SYSTEM$GET_ICEBERG_TABLE_INFORMATION` as the table owner and check `status = success`. The function can generate pending metadata; this makes the lab's initial publication explicit. It is not a command that consumers must run before each read. `SNOWFLAKE_MANAGED` is a reserved storage setting, not a volume you need to create.

```sql
CREATE ROLE HORIZON_ORDERS_READER;
GRANT USAGE ON DATABASE CURATED TO ROLE HORIZON_ORDERS_READER;
GRANT USAGE ON SCHEMA CURATED.SALES TO ROLE HORIZON_ORDERS_READER;
GRANT SELECT ON TABLE CURATED.SALES.ORDERS TO ROLE HORIZON_ORDERS_READER;

CREATE USER HORIZON_ORDERS_SVC
    TYPE = SERVICE
    DEFAULT_ROLE = HORIZON_ORDERS_READER;
GRANT ROLE HORIZON_ORDERS_READER TO USER HORIZON_ORDERS_SVC;
```

For this PAT-based lab, confirm that the account's approved network policy allows the clients' outbound addresses and that applicable authentication policies permit PATs. Service-user PATs require a network policy by default; Horizon does not support user-level network policies for this path. Do not loosen a production account policy to run the lab. If PATs are not allowed, use an approved [Horizon authentication method](https://docs.snowflake.com/en/user-guide/tables-iceberg-access-using-external-query-engine-snowflake-horizon#step-3-obtain-an-access-token-for-authentication).

```sql
ALTER USER HORIZON_ORDERS_SVC ADD PAT HORIZON_ORDERS_LAB_PAT
    ROLE_RESTRICTION = 'HORIZON_ORDERS_READER'
    DAYS_TO_EXPIRY = 7;
```

Save the returned `token_secret` to an approved secret store immediately; Snowflake returns it only when created. Inject it into each process as `HORIZON_PAT`. Do not print it or commit it to source. This lab shares a reader role; in production, prefer a separate service identity and credential for each workload so access and rotation can be managed independently. Neither client needs a grant on the Snowflake compute warehouse for the direct-read path.

**If you own the bucket:** configure and [verify an S3 external volume](https://docs.snowflake.com/en/user-guide/tables-iceberg-configure-external-volume-s3) first. Use its name for `EXTERNAL_VOLUME` and a dedicated `BASE_LOCATION` for the table in the DDL; keep `CATALOG = 'SNOWFLAKE'`. The table owner must keep `USAGE` on that volume for credential vending. Check storage and, if using SSE-KMS, key permissions. The REST endpoint and client setup do not change because storage changes; the client region and cloud file I/O must still match the actual storage.

## 3. Example 1: Verify Catalog Access with REST

Run this from the same network as an external client. Set `HORIZON_URI` to the account-specific endpoint above, without a trailing slash, and inject `HORIZON_PAT` as described in the setup. Requires Bash, `curl`, and Python 3. Use the exchanged bearer token for this diagnostic; the Spark and Trino configurations below use the original PAT as their exchange credential.

```bash
(
  set -euo pipefail
  : "${HORIZON_URI:?Set the account-specific Horizon REST URI}"
  : "${HORIZON_PAT:?Inject the reader PAT from the secret store}"

  access_token=$(
    printf '%s' "$HORIZON_PAT" |
      curl -fsS "$HORIZON_URI/v1/oauth/tokens" \
        --data-urlencode 'grant_type=client_credentials' \
        --data-urlencode 'scope=session:role:HORIZON_ORDERS_READER' \
        --data-urlencode 'client_secret@-' |
      python3 -c '
import json
import sys

token = json.load(sys.stdin).get("access_token")
if not isinstance(token, str) or not token:
    raise SystemExit("The token endpoint did not return an access token")
print(token)
'
  )

  printf 'Authorization: Bearer %s\n' "$access_token" |
    curl -fsS -H @- "$HORIZON_URI/v1/config?warehouse=CURATED" |
    python3 -c 'import json, sys; print(json.load(sys.stdin)["overrides"]["prefix"])'

  printf 'Authorization: Bearer %s\n' "$access_token" |
    curl -fsS -H @- "$HORIZON_URI/v1/CURATED/namespaces/SALES/tables/ORDERS" |
    python3 -c '
import json
import sys

table = json.load(sys.stdin)
metadata = table["metadata"]
snapshot_id = metadata["current-snapshot-id"]
if type(snapshot_id) is not int or snapshot_id == -1:
    raise SystemExit("ORDERS has no current Iceberg snapshot")
print(json.dumps({
    "format_version": metadata["format-version"],
    "current_snapshot_id": snapshot_id,
    "metadata_location": table["metadata-location"],
}, indent=2))
'
)
```

Expect the `CURATED` prefix, format version `2`, and an exact snapshot ID (keep it as a 64-bit integer, not a floating-point number). Snowflake uppercases unquoted identifiers; the raw REST paths use the uppercase names from this DDL. This probe intentionally does not request or print storage credentials. A row-level query in the next examples verifies the file-read path.

## 4. Example 2: Read with PySpark

This example uses Spark 3.5 with Scala 2.12 and the Iceberg runtime and AWS bundle versions shown in Snowflake's Spark setup guide. Save the snippet as `read_horizon_orders.py`. Set `HORIZON_URI`, `HORIZON_PAT`, and `ICEBERG_STORAGE_REGION` (`us-west-2` in this lab) in the Spark driver's environment.

```python
import os

from pyspark.sql import SparkSession

uri = os.environ["HORIZON_URI"]
catalog = "spark.sql.catalog.sf_iceberg"

spark = (
    SparkSession.builder.appName("HorizonOrdersReader")
    .config("spark.redaction.regex", "(?i)secret|password|token|access[.]key|credential")
    .config(catalog, "org.apache.iceberg.spark.SparkCatalog")
    .config(f"{catalog}.type", "rest")
    .config(f"{catalog}.uri", uri)
    .config(f"{catalog}.warehouse", "CURATED")
    .config(f"{catalog}.credential", os.environ["HORIZON_PAT"])
    .config(f"{catalog}.oauth2-server-uri", f"{uri}/v1/oauth/tokens")
    .config(f"{catalog}.scope", "session:role:HORIZON_ORDERS_READER")
    .config(f"{catalog}.client.region", os.environ["ICEBERG_STORAGE_REGION"])
    .config(f"{catalog}.header.X-Iceberg-Access-Delegation", "vended-credentials")
    .config("spark.sql.iceberg.vectorization.enabled", "false")
    .getOrCreate()
)

try:
    spark.sql("SHOW TABLES IN sf_iceberg.SALES").show()
    spark.sql("""
        SELECT ORDER_ID, AMOUNT
        FROM sf_iceberg.SALES.ORDERS
        WHERE ORDER_DATE = DATE '2026-01-15'
        ORDER BY ORDER_ID
    """).show()
finally:
    spark.stop()
```

```bash
spark-submit --master 'local[*]' \
  --packages org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.9.1,org.apache.iceberg:iceberg-aws-bundle:1.9.1 \
  read_horizon_orders.py
```

Expect `(1001, 19.90)` and `(1002, 25.00)`. The date predicate and the projection of `AMOUNT` exercise a data-file read; listing tables alone cannot prove storage access. This is the direct Iceberg client configuration for the lab table, which has no row access or masking policies.

## 5. Example 3: Read with Trino

On an existing Trino cluster with the Iceberg connector (properties below are documented for Trino 484), configure the static catalog as `etc/catalog/sf_iceberg.properties`. Replace `<account_identifier>` and use the same storage region as above. Make `HORIZON_PAT` available to the Trino processes through provisioning, not a plaintext properties file. Reload the static catalog via the cluster's normal deployment or restart process.

```properties
connector.name=iceberg
iceberg.catalog.type=rest
iceberg.security=read_only
iceberg.rest-catalog.uri=https://<account_identifier>.snowflakecomputing.com/polaris/api/catalog
iceberg.rest-catalog.warehouse=CURATED
iceberg.rest-catalog.security=OAUTH2
iceberg.rest-catalog.oauth2.server-uri=https://<account_identifier>.snowflakecomputing.com/polaris/api/catalog/v1/oauth/tokens
iceberg.rest-catalog.oauth2.credential=${ENV:HORIZON_PAT}
iceberg.rest-catalog.oauth2.scope=session:role:HORIZON_ORDERS_READER
iceberg.rest-catalog.oauth2.token-exchange-enabled=false
iceberg.rest-catalog.vended-credentials-enabled=true
iceberg.rest-catalog.case-insensitive-name-matching=true
iceberg.rest-catalog.view-endpoints-enabled=false
fs.s3.enabled=true
s3.region=us-west-2
```

Trino uses the PAT with the `client_credentials` flow; disabling `oauth2.token-exchange-enabled` here disables the distinct OAuth token-exchange grant, not the initial PAT-to-access-token request. The S3 setting enables the filesystem that uses Horizon's vended credentials; do not add static S3 keys for this recipe. Case-insensitive matching resolves Trino's lowercase names to the uppercase Snowflake names. Avoid identifiers that differ only by case. All Trino queries through this catalog use the configured Snowflake service identity, not individual Trino users' Snowflake roles; enforce any additional user-level access in Trino.

```sql
SHOW TABLES FROM sf_iceberg.sales;

SELECT order_id, amount
FROM sf_iceberg.sales.orders
WHERE order_date = DATE '2026-01-15'
ORDER BY order_id;
```

Expect the same two rows as Spark. If metadata resolves but the `SELECT` fails, debug file access separately from the REST login.

## 6. Prove It Is the Same Table, Not a Copy

Record the initial `current_snapshot_id` from the REST probe. As the Snowflake publisher, run:

```sql
UPDATE CURATED.SALES.ORDERS
SET AMOUNT = 30.00
WHERE ORDER_ID = 1002;

SELECT SYSTEM$GET_ICEBERG_TABLE_INFORMATION('CURATED.SALES.ORDERS');
```

1. Check that the metadata call succeeds, then rerun the REST probe and confirm the snapshot ID changed. The ID is opaque; do not compare it numerically.
2. Rerun the Spark script in a fresh session and repeat the Trino query. Both should now return `(1002, 30.00)` alongside the unchanged `(1001, 19.90)`. No `COPY`, file export, re-registration, or catalog sync is involved.
3. If REST sees the new snapshot but a client does not, check client metadata or application caching and whether the client is pinned to a snapshot. An in-flight query can finish on the snapshot it already selected.
4. As a negative test in an isolated lab, try to load another Iceberg table in `CURATED.SALES` that the reader role was not granted, confirming it has no inherited access. The table must not be readable through the same credentials.

After the lab, revoke the PAT and remove it from the test runtimes and secret store. Retire only the catalog configuration and Snowflake objects dedicated to the lab.

## 7. Trade-offs and Failure Signals

| Decision or signal | What to check |
| --- | --- |
| Native table plus exports vs Horizon | For a daily ML extract, native plus a versioned export can be simpler. If clients need to follow ongoing publications without reconciling separate copies, an Iceberg contract has more value. Native tables cannot be loaded through the Iceberg REST API; Snowflake connectors provide a different SQL execution path. |
| Snowflake-managed storage vs external volume | Managed storage avoids customer bucket and IAM setup. An external volume keeps files in a bucket you own but adds cloud IAM, encryption, billing, and recovery responsibilities. Changing storage does not change catalog authority. |
| Horizon vs an external catalog | Horizon avoids a separate catalog for Snowflake-owned tables. If a catalog outside Snowflake already owns the table and coordinates commits, keep it authoritative; openness does not require migrating ownership to Snowflake. |
| Auth or metadata lookup fails | Check token expiry, role scope, network policy, account URI, database and namespace, identifier case, and grants. A healthy `/v1/config` is not a substitute for testing the table lookup. |
| Metadata works, but row reads fail or are slow | Check storage credential vending, the engine's S3 support and network route, storage region, and KMS permissions where applicable. When reads succeed but are slow, measure planning time, file count and size, scan bytes, and transfer before changing warehouse size. |
| Row access or masking is required | These direct-read recipes do not configure fine-grained policy enforcement. Use a supported Horizon Scan Plan API client or the documented Snowflake Spark policy connector path; the latter routes work through Snowflake. Test both authorized and restricted access, not just an admin's successful query. |
| Another engine needs to write | Treat this as a separate design. Supported external writes require privileges and compatible engine, table version, and operations. Agree on who owns schema changes and maintenance, and test conflicts and delete semantics before granting write access. |

Measure p95 query latency in each engine, Snowflake publication-to-visible lag, file scan volume, catalog traffic, and total cost: external compute, storage and requests, Snowflake publication and maintenance, applicable catalog charges, and egress. Before relying on the shared contract, test schema evolution and retained snapshots with the exact engine versions. An open format does not guarantee feature parity or identical performance across engines.

## References

- [Snowflake: Access Snowflake-managed Iceberg tables via Horizon](https://docs.snowflake.com/en/user-guide/tables-iceberg-access-using-external-query-engine-snowflake-horizon)
- [Snowflake: Managed Iceberg storage](https://docs.snowflake.com/en/user-guide/tables-iceberg-internal-storage)
- [Snowflake: Iceberg metadata and retention](https://docs.snowflake.com/en/user-guide/tables-iceberg-metadata)
- [Snowflake: PAT prerequisites](https://docs.snowflake.com/en/user-guide/programmatic-access-tokens#prerequisites)
- [Snowflake: Data protection policies for external Iceberg engines](https://docs.snowflake.com/en/user-guide/tables-iceberg-query-using-external-query-engine-snowflake-horizon-enforce-access-policies)
- [Trino: Iceberg REST catalog](https://trino.io/docs/current/object-storage/metastores.html#rest-catalog)
- [Trino: Native S3 filesystem](https://trino.io/docs/current/object-storage/file-system-s3.html)
- [Trino: Secret references](https://trino.io/docs/current/security/secrets.html)
