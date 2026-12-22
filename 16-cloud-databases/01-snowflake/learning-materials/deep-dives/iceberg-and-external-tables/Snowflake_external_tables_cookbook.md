# External Tables: Discovery to Production Native Ingestion

This cookbook supplies the configuration and code missing from a simple `CREATE EXTERNAL TABLE` example. It uses one AWS S3 feed and shares its setup across four paths:

| Path | Use it when | What remains your responsibility |
| --- | --- | --- |
| Manual JSON discovery | Inspect an unfamiliar feed or read it occasionally. | File registration, parsing diagnostics, completeness, and query cost. |
| S3 event-driven external access | External reads meet the SLA but file arrivals need automated visibility. | Notification health and business-batch readiness; events do not validate rows. |
| Parquet external access | Existing columnar files can be read in place. | File layout, partitions, schema compatibility, and completeness. |
| Production `COPY` to native serving | A validated contract is reused by BI or transformations. | Immutable delivery, manifest, validation, retries, corrections, and publication. |

The production path is a **versioned change-feed design**, not a universal template for arbitrary partner data. All code assumes the contract described below. Validate the cloud configuration and SQL on a non-production Snowflake account before deployment; the examples have not been executed against a live account.

## 1. Shared Contract and Cloud Access

### 1.1 Delivery contract

Use an existing dedicated bucket (`company-raw` is a placeholder). The stage points to `s3://company-raw/orders/`. Example file key:

```text
orders/dt=2026-03-20/batch=b20260320_001/part-0001.json
```

Save this as `part-0001.json`: one JSON object per line, not an outer array.

```jsonl
{"order_id":"o1001","source_version":1,"order_date":"2026-03-20","amount":"19.90","is_deleted":false}
{"order_id":"o1002","source_version":1,"order_date":"2026-03-20","amount":"25.00","is_deleted":false}
```

The production contract is:

- `order_id` is a nonempty string, canonicalized with `TRIM`, and the serving grain is one current state per order.
- `source_version` is a positive JSON integer, monotonically increasing **per order**. It is not the upload time or a filename order.
- Non-deleted records carry the full row image, an ISO date and a nonnegative decimal amount with at most two fractional digits. Amount is a JSON string to avoid implicit numeric rounding.
- `is_deleted` is a JSON boolean. A delete is a higher-version tombstone; its date and amount may be absent. Absence from a batch is **not** deletion.
- A batch contains at most one state per order. Duplicate keys are rejected rather than resolved with an arbitrary `ROW_NUMBER`.
- Objects and manifest entries are immutable after readiness. Corrections are new batches with new versions. A trusted delivery controller declares the exact file names, positive per-file row counts and total file count, only after all uploads finish.
- This implementation accepts 1-1,000 files per batch and no empty files or empty batches. Split larger deliveries explicitly; do not silently truncate a manifest.

`dt` is the **delivery date** used for file pruning, not a guarantee that every row has that business date. Late corrections can change older orders. External tables do not expose S3 object version history; versioning alone does not make mutable keys safe.

### 1.2 Read-only AWS IAM role

An AWS administrator creates `snowflake-orders-read` and attaches this scoped policy. Replace the bucket/account names. Keep bucket-location access separate from the prefix-constrained listing permission.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::company-raw"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::company-raw",
      "Condition": {"StringLike": {"s3:prefix": ["orders/", "orders/*"]}}
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::company-raw/orders/*"
    }
  ]
}
```

This role has no object write/delete permission. If files use SSE-KMS, also grant the required `kms:Decrypt` permission on the specific key and allow the role in the key policy. Check bucket policies, organization restrictions and the network route as well as IAM.

Save the policy as `orders-read-policy.json`. For a new role, save this bootstrap trust policy as `orders-bootstrap-trust.json`, using your actual provisioning identity:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::123456789012:role/platform-provisioner"},
    "Action": "sts:AssumeRole"
  }]
}
```

```bash
aws iam create-role \
  --role-name snowflake-orders-read \
  --assume-role-policy-document file://orders-bootstrap-trust.json
aws iam put-role-policy \
  --role-name snowflake-orders-read \
  --policy-name OrdersReadOnly \
  --policy-document file://orders-read-policy.json
```

### 1.3 Snowflake storage integration and trust

Run once with a provisioning role authorized to create integrations:

```sql
CREATE STORAGE INTEGRATION ORDERS_S3_INT
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = S3
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::123456789012:role/snowflake-orders-read'
  STORAGE_ALLOWED_LOCATIONS = ('s3://company-raw/orders/');

DESC INTEGRATION ORDERS_S3_INT;
```

Take `STORAGE_AWS_IAM_USER_ARN` and `STORAGE_AWS_EXTERNAL_ID` from the actual output. The AWS administrator updates the IAM role's trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "<STORAGE_AWS_IAM_USER_ARN>"},
    "Action": "sts:AssumeRole",
    "Condition": {"StringEquals": {"sts:ExternalId": "<STORAGE_AWS_EXTERNAL_ID>"}}
  }]
}
```

Do not reuse another integration's external ID or routinely `CREATE OR REPLACE` the integration: recreation can change its identity/trust and break dependent access.

Save the completed Snowflake trust document as `orders-snowflake-trust.json` and replace the bootstrap trust:

```bash
aws iam update-assume-role-policy \
  --role-name snowflake-orders-read \
  --policy-document file://orders-snowflake-trust.json
```

### 1.4 Database, roles, stage and format

One-time provisioning, under an authorized administrator:

```sql
CREATE DATABASE ORDERS_PLATFORM;
CREATE SCHEMA ORDERS_PLATFORM.EXT;
CREATE SCHEMA ORDERS_PLATFORM.RAW;
CREATE SCHEMA ORDERS_PLATFORM.CONTROL;
CREATE SCHEMA ORDERS_PLATFORM.CURATED;

CREATE ROLE ORDERS_PIPELINE_OWNER;
CREATE ROLE ORDERS_DISCOVERY_READER;
CREATE ROLE ORDERS_BI_READER;
CREATE ROLE ORDERS_DELIVERY_CONTROLLER;
GRANT ROLE ORDERS_PIPELINE_OWNER TO ROLE SYSADMIN;

GRANT USAGE ON DATABASE ORDERS_PLATFORM TO ROLE ORDERS_PIPELINE_OWNER;
GRANT USAGE ON ALL SCHEMAS IN DATABASE ORDERS_PLATFORM TO ROLE ORDERS_PIPELINE_OWNER;
GRANT CREATE STAGE, CREATE FILE FORMAT, CREATE EXTERNAL TABLE
  ON SCHEMA ORDERS_PLATFORM.EXT TO ROLE ORDERS_PIPELINE_OWNER;
GRANT CREATE TABLE, CREATE VIEW
  ON SCHEMA ORDERS_PLATFORM.RAW TO ROLE ORDERS_PIPELINE_OWNER;
GRANT CREATE TABLE, CREATE PROCEDURE, CREATE TASK
  ON SCHEMA ORDERS_PLATFORM.CONTROL TO ROLE ORDERS_PIPELINE_OWNER;
GRANT CREATE TABLE, CREATE VIEW
  ON SCHEMA ORDERS_PLATFORM.CURATED TO ROLE ORDERS_PIPELINE_OWNER;
GRANT USAGE ON INTEGRATION ORDERS_S3_INT TO ROLE ORDERS_PIPELINE_OWNER;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE ORDERS_PIPELINE_OWNER;

CREATE WAREHOUSE ORDERS_INGEST_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;
GRANT USAGE ON WAREHOUSE ORDERS_INGEST_WH TO ROLE ORDERS_PIPELINE_OWNER;
```

Use independently managed discovery/BI warehouses and grant their use to the corresponding reader roles. Assign those roles to the actual users/service identities through your normal identity-management process. Separate resource-monitor budgets and ingestion/BI compute when workload isolation is needed.

As the pipeline owner, create the shared objects:

```sql
USE ROLE ORDERS_PIPELINE_OWNER;
USE WAREHOUSE ORDERS_INGEST_WH;

CREATE FILE FORMAT ORDERS_PLATFORM.EXT.ORDERS_JSON
  TYPE = JSON
  MULTI_LINE = FALSE
  STRIP_OUTER_ARRAY = FALSE
  ALLOW_DUPLICATE = FALSE
  STRIP_NULL_VALUES = FALSE
  REPLACE_INVALID_CHARACTERS = FALSE;

CREATE STAGE ORDERS_PLATFORM.EXT.ORDERS_STAGE
  URL = 's3://company-raw/orders/'
  STORAGE_INTEGRATION = ORDERS_S3_INT
  FILE_FORMAT = ORDERS_PLATFORM.EXT.ORDERS_JSON;

LIST @ORDERS_PLATFORM.EXT.ORDERS_STAGE;
```

For a dedicated feed prefix, enforce no-overwrite delivery. Merge these deny statements into the bucket's existing policy after security review; do not replace unrelated bucket policies:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireConditionalCreationForOrders",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::company-raw/orders/*",
      "Condition": {
        "Null": {"s3:if-none-match": "true"},
        "Bool": {"s3:ObjectCreationOperation": "true"}
      }
    },
    {
      "Sid": "PreventOrdersKeyReuseByDeletion",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:DeleteObject", "s3:DeleteObjectVersion"],
      "Resource": "arn:aws:s3:::company-raw/orders/*"
    }
  ]
}
```

Use a producer identity with scoped `s3:PutObject`; the reader role above cannot upload. An authorized producer uploads the fixture:

```bash
aws s3api put-object \
  --bucket company-raw \
  --key orders/dt=2026-03-20/batch=b20260320_001/part-0001.json \
  --body part-0001.json \
  --if-none-match '*' \
  --checksum-algorithm SHA256
```

A repeated upload must fail rather than overwrite. Conditional-write policies affect copy/multipart tooling; verify your producer supports them. Align retention and lifecycle policies with the replay window: IAM delete denial does not replace lifecycle governance. Maintain a separate approved archival/decommission process.

## 2. Manual Discovery and Lightweight Reads

### 2.1 Register files, not native rows

As the pipeline owner:

```sql
CREATE EXTERNAL TABLE ORDERS_PLATFORM.EXT.ORDERS_JSON_EXT (
    delivery_date DATE AS (
      TO_DATE(REGEXP_SUBSTR(
        METADATA$FILENAME, 'dt=([0-9]{4}-[0-9]{2}-[0-9]{2})', 1, 1, 'e', 1
      ), 'YYYY-MM-DD')
    ),
    order_id VARCHAR AS (VALUE:order_id::VARCHAR),
    order_date DATE AS (TRY_TO_DATE(VALUE:order_date::VARCHAR, 'YYYY-MM-DD')),
    amount NUMBER(18,2) AS (TRY_TO_DECIMAL(VALUE:amount::VARCHAR, 18, 2))
)
PARTITION BY (delivery_date)
LOCATION = @ORDERS_PLATFORM.EXT.ORDERS_STAGE
REFRESH_ON_CREATE = FALSE
AUTO_REFRESH = FALSE
PATTERN = '.*part-[0-9]+[.]json'
FILE_FORMAT = (FORMAT_NAME = 'ORDERS_PLATFORM.EXT.ORDERS_JSON');

ALTER EXTERNAL TABLE ORDERS_PLATFORM.EXT.ORDERS_JSON_EXT
  REFRESH 'dt=2026-03-20/';

SELECT METADATA$FILENAME AS src_file, VALUE, order_id, order_date, amount
FROM ORDERS_PLATFORM.EXT.ORDERS_JSON_EXT
WHERE delivery_date = DATE '2026-03-20';
```

The extracted path component avoids assuming that `METADATA$FILENAME` has a particular number of leading segments. Inspect actual filenames. `delivery_date` pruning requires the declared `PARTITION BY`; a business-date predicate alone need not eliminate delivery folders.

`TRY_*` in this exploration schema makes unexpected values observable as nulls, not acceptable by default. Inspect the raw `VALUE` alongside cast failures:

```sql
SELECT METADATA$FILENAME AS src_file,
       COUNT(*) AS scanned_rows,
       COUNT_IF(order_id IS NULL OR TRIM(order_id) = '') AS missing_ids,
       COUNT_IF(VALUE:amount IS NOT NULL AND amount IS NULL) AS bad_amounts
FROM ORDERS_PLATFORM.EXT.ORDERS_JSON_EXT
WHERE delivery_date = DATE '2026-03-20'
GROUP BY METADATA$FILENAME;
```

### 2.2 Separate registration from completeness

```sql
SELECT file_name, registered_on, file_size, last_modified
FROM TABLE(ORDERS_PLATFORM.INFORMATION_SCHEMA.EXTERNAL_TABLE_FILES(
  TABLE_NAME => 'ORDERS_PLATFORM.EXT.ORDERS_JSON_EXT'
));

SELECT job_created_time, file_name, operation_status, message
FROM TABLE(ORDERS_PLATFORM.INFORMATION_SCHEMA.EXTERNAL_TABLE_FILE_REGISTRATION_HISTORY(
  TABLE_NAME => 'ORDERS_PLATFORM.EXT.ORDERS_JSON_EXT',
  START_TIME => DATEADD(hour, -24, CURRENT_TIMESTAMP())
))
ORDER BY job_created_time DESC;
```

These checks prove which files were registered, not that every row parsed or the full delivery arrived. Compare with an independent producer manifest. Snowflake documents that an external scan can skip a problematic file or return a scanned portion. Do not promote a financial dataset because `SELECT COUNT(*)` completed without a SQL exception.

Grant discovery access after provisioning:

```sql
GRANT USAGE ON DATABASE ORDERS_PLATFORM TO ROLE ORDERS_DISCOVERY_READER;
GRANT USAGE ON SCHEMA ORDERS_PLATFORM.EXT TO ROLE ORDERS_DISCOVERY_READER;
GRANT USAGE ON STAGE ORDERS_PLATFORM.EXT.ORDERS_STAGE TO ROLE ORDERS_DISCOVERY_READER;
GRANT USAGE ON FILE FORMAT ORDERS_PLATFORM.EXT.ORDERS_JSON TO ROLE ORDERS_DISCOVERY_READER;
GRANT SELECT ON TABLE ORDERS_PLATFORM.EXT.ORDERS_JSON_EXT TO ROLE ORDERS_DISCOVERY_READER;
```

**Good:** a monthly selective archive check, with registration/completeness monitoring and no unnecessary native copy. **Bad:** a latency-sensitive dashboard repeatedly scanning an unpartitioned raw feed with no completeness check. Manual refresh is simple and explicit, but adds an operator/scheduler responsibility and listing cost.

## 3. Variation: Event-Driven S3 Refresh

This SQS route requires an AWS-hosted Snowflake account and a bucket/queue in compatible AWS regions. Reuse section 1; create a separate external table for this variation:

```sql
CREATE EXTERNAL TABLE ORDERS_PLATFORM.EXT.ORDERS_AUTO_EXT (
    delivery_date DATE AS (
      TO_DATE(REGEXP_SUBSTR(
        METADATA$FILENAME, 'dt=([0-9]{4}-[0-9]{2}-[0-9]{2})', 1, 1, 'e', 1
      ), 'YYYY-MM-DD')
    )
)
PARTITION BY (delivery_date)
LOCATION = @ORDERS_PLATFORM.EXT.ORDERS_STAGE
REFRESH_ON_CREATE = FALSE
AUTO_REFRESH = TRUE
PATTERN = '.*part-[0-9]+[.]json'
FILE_FORMAT = (FORMAT_NAME = 'ORDERS_PLATFORM.EXT.ORDERS_JSON');

SHOW EXTERNAL TABLES LIKE 'ORDERS_AUTO_EXT' IN SCHEMA ORDERS_PLATFORM.EXT;
```

Take the actual `notification_channel` SQS ARN from the result. Snowflake manages this queue. For a **dedicated new bucket with no existing notifications**, the notification document is:

```json
{
  "QueueConfigurations": [{
    "Id": "snowflake-orders-external-refresh",
    "QueueArn": "<notification_channel ARN>",
    "Events": ["s3:ObjectCreated:*", "s3:ObjectRemoved:*"],
    "Filter": {"Key": {"FilterRules": [
      {"Name": "prefix", "Value": "orders/"},
      {"Name": "suffix", "Value": ".json"}
    ]}}
  }]
}
```

Save the completed document as `orders-notifications.json`. An AWS administrator first inspects the existing configuration:

```bash
aws s3api get-bucket-notification-configuration --bucket company-raw

# Only for the dedicated bucket, or with a reviewed merged configuration:
aws s3api put-bucket-notification-configuration \
  --bucket company-raw \
  --notification-configuration file://orders-notifications.json
```

That API replaces the whole notification configuration. Never overwrite another team's notifications. S3 disallows conflicting/overlapping notification rules; if this prefix already has a subscriber, use the [documented SNS fan-out route](https://docs.snowflake.com/en/user-guide/tables-external-s3#option-2-configure-amazon-sns) instead of adding a conflicting SQS rule.

Finish by reconciling pre-existing files and observing the internal metadata-refresh pipe:

```sql
ALTER EXTERNAL TABLE ORDERS_PLATFORM.EXT.ORDERS_AUTO_EXT REFRESH;
SELECT SYSTEM$EXTERNAL_TABLE_PIPE_STATUS('ORDERS_PLATFORM.EXT.ORDERS_AUTO_EXT');

SELECT delivery_date, COUNT(*) AS scanned_rows
FROM ORDERS_PLATFORM.EXT.ORDERS_AUTO_EXT
WHERE delivery_date = DATE '2026-03-20'
GROUP BY delivery_date;
```

Then upload a **new** batch/file key using the producer command from section 1 and verify registration without manually refreshing. Monitor pipe faults, queued files, registration failures, and observed arrival-to-visible lag. A quiet queue does not prove an upstream producer is healthy. Metadata refresh is asynchronous and is not native ingestion, a row-quality check, or a business-batch completion signal.

**Good:** automated discovery for a regularly arriving immutable feed. **Bad:** assuming `AUTO_REFRESH = TRUE` means immediate, complete, validated finance data. Trade-off: less manual registration but more event configuration, monitoring, and notification/maintenance cost.

## 4. Variation: Read Existing Parquet Files

Reuse section 1's cloud role/integration but scope its allowed locations and IAM policy to the Parquet feed as well if it is elsewhere. For files under `s3://company-raw/orders/parquet/dt=2026-03-20/`:

```sql
CREATE FILE FORMAT ORDERS_PLATFORM.EXT.ORDERS_PARQUET TYPE = PARQUET;
CREATE STAGE ORDERS_PLATFORM.EXT.ORDERS_PARQUET_STAGE
  URL = 's3://company-raw/orders/parquet/'
  STORAGE_INTEGRATION = ORDERS_S3_INT
  FILE_FORMAT = ORDERS_PLATFORM.EXT.ORDERS_PARQUET;

CREATE EXTERNAL TABLE ORDERS_PLATFORM.EXT.ORDERS_PARQUET_EXT (
    delivery_date DATE AS (
      TO_DATE(REGEXP_SUBSTR(
        METADATA$FILENAME, 'dt=([0-9]{4}-[0-9]{2}-[0-9]{2})', 1, 1, 'e', 1
      ), 'YYYY-MM-DD')
    ),
    order_id VARCHAR AS (VALUE:order_id::VARCHAR),
    amount NUMBER(18,2) AS (VALUE:amount::NUMBER(18,2))
)
PARTITION BY (delivery_date)
LOCATION = @ORDERS_PLATFORM.EXT.ORDERS_PARQUET_STAGE
REFRESH_ON_CREATE = FALSE
AUTO_REFRESH = FALSE
PATTERN = '.*[.]parquet'
FILE_FORMAT = (FORMAT_NAME = 'ORDERS_PLATFORM.EXT.ORDERS_PARQUET');

ALTER EXTERNAL TABLE ORDERS_PLATFORM.EXT.ORDERS_PARQUET_EXT REFRESH;
SELECT order_id, amount
FROM ORDERS_PLATFORM.EXT.ORDERS_PARQUET_EXT
WHERE delivery_date = DATE '2026-03-20';
```

**Good:** selective reads of properly sized columnar files with stable paths and a known schema. **Bad:** millions of tiny files or treating a plain Parquet directory as an Iceberg snapshot. Measure bytes, scan time, file count and query latency; being Parquet is not a performance guarantee. Snowflake also documents Parquet Direct as a preview read-only Iceberg option; verify availability and limitations before choosing it.

For production ingestion, reuse section 5's manifest, native landing and publication design, replacing the stage/format and validating the Parquet field types. Do not reuse the JSON-specific type checks unchanged if Parquet amounts are numeric.

## 5. Production Native Ingestion: Validate Then Publish

### 5.1 Storage and audit tables

This path uses the same immutable objects and stage. The external table may remain for discovery, but production `COPY` reads **directly from the stage**. Run DDL once as `ORDERS_PIPELINE_OWNER`; manage later schema changes through reviewed migrations rather than recreating tables.

```sql
CREATE TABLE ORDERS_PLATFORM.CONTROL.READY_BATCHES (
    batch_id VARCHAR NOT NULL,
    expected_files NUMBER(10,0) NOT NULL,
    ready_at TIMESTAMP_LTZ NOT NULL
);
CREATE TABLE ORDERS_PLATFORM.CONTROL.BATCH_FILES (
    batch_id VARCHAR NOT NULL,
    src_file VARCHAR NOT NULL,
    expected_rows NUMBER(38,0) NOT NULL
);
CREATE TABLE ORDERS_PLATFORM.CONTROL.ATTEMPTS (
    attempt_id VARCHAR NOT NULL,
    batch_id VARCHAR NOT NULL,
    status VARCHAR NOT NULL,
    started_at TIMESTAMP_LTZ NOT NULL,
    finished_at TIMESTAMP_LTZ,
    copy_query_id VARCHAR,
    error_code NUMBER,
    error_message VARCHAR
);
CREATE TABLE ORDERS_PLATFORM.CONTROL.PUBLISHED_BATCHES (
    batch_id VARCHAR NOT NULL,
    attempt_id VARCHAR NOT NULL,
    published_at TIMESTAMP_LTZ NOT NULL
);
CREATE TABLE ORDERS_PLATFORM.RAW.ORDERS_LANDING (
    attempt_id VARCHAR NOT NULL,
    batch_id VARCHAR NOT NULL,
    payload VARIANT,
    src_file VARCHAR,
    src_row NUMBER,
    file_content_key VARCHAR,
    scanned_at TIMESTAMP_LTZ
);
CREATE TABLE ORDERS_PLATFORM.CURATED.ORDER_STATE (
    order_id VARCHAR NOT NULL,
    source_version NUMBER(38,0) NOT NULL,
    order_date DATE,
    amount NUMBER(18,2),
    is_deleted BOOLEAN NOT NULL,
    source_batch_id VARCHAR NOT NULL
);
CREATE VIEW ORDERS_PLATFORM.CURATED.ORDERS AS
SELECT order_id, order_date, amount
FROM ORDERS_PLATFORM.CURATED.ORDER_STATE
WHERE NOT is_deleted;
```

The raw attempt table preserves payload and provenance for failed business validation and replay investigations. A parsing-aborted `COPY` is not guaranteed to retain its rows; keep the immutable source files and Query History for those failures. Raw data is not exposed to BI. Retaining tombstones in `ORDER_STATE` prevents an older replay from resurrecting a deleted order. Uniqueness on standard Snowflake tables is not enforced by a declared primary key; this design explicitly checks it and requires a single publishing writer.

### 5.2 Typed validation, without silent defaults

```sql
CREATE VIEW ORDERS_PLATFORM.RAW.ORDERS_TYPED AS
WITH typed AS (
  SELECT attempt_id, batch_id, payload, src_file, src_row,
         NULLIF(TRIM(payload:order_id::VARCHAR), '') AS order_id,
         TRY_TO_NUMBER(payload:source_version::VARCHAR, 38, 0) AS source_version,
         TRY_TO_DATE(payload:order_date::VARCHAR, 'YYYY-MM-DD') AS order_date,
         TRY_TO_DECIMAL(payload:amount::VARCHAR, 18, 2) AS amount,
         TRY_TO_BOOLEAN(payload:is_deleted::VARCHAR) AS is_deleted
  FROM ORDERS_PLATFORM.RAW.ORDERS_LANDING
)
SELECT *,
       COALESCE(
         IS_OBJECT(payload)
         AND TYPEOF(payload:order_id) = 'VARCHAR'
         AND order_id IS NOT NULL
         AND TYPEOF(payload:source_version) = 'INTEGER'
         AND source_version > 0
         AND TYPEOF(payload:is_deleted) = 'BOOLEAN'
         AND is_deleted IS NOT NULL
         AND (
           is_deleted
           OR (
             TYPEOF(payload:order_date) = 'VARCHAR'
             AND REGEXP_LIKE(payload:order_date::VARCHAR, '[0-9]{4}-[0-9]{2}-[0-9]{2}')
             AND order_date IS NOT NULL
             AND TYPEOF(payload:amount) = 'VARCHAR'
             AND REGEXP_LIKE(payload:amount::VARCHAR, '[0-9]+([.][0-9]{1,2})?')
             AND amount IS NOT NULL
           )
         ),
         FALSE
       ) AS valid_row
FROM typed;
```

Here `TRY_*` is diagnostic: every invalid row causes the **whole batch** to fail. `valid_row = FALSE` is not a filter that silently drops rejected records. Explicit amount validation rejects `"19.999"` rather than rounding it into apparently valid money.

### 5.3 Complete loader

Call the procedure with autocommit enabled and **without an enclosing caller transaction**. Raw load/audit statements are committed before the explicit publication transaction. The single writer requirement covers the task, manual calls, schema changes and direct writes to the target; a ledger check is not a concurrent distributed lock.

```sql
CREATE PROCEDURE ORDERS_PLATFORM.CONTROL.INGEST_BATCH(P_BATCH_ID VARCHAR)
RETURNS VARCHAR
LANGUAGE SQL
EXECUTE AS OWNER
AS
$$
DECLARE
  v_attempt VARCHAR DEFAULT UUID_STRING();
  v_n NUMBER;
  v_expected_files NUMBER;
  v_file_list VARCHAR;
  v_copy_sql VARCHAR;
  v_copy_id VARCHAR;
  invalid_manifest EXCEPTION (-20001, 'Invalid or unsealed batch manifest');
  incomplete_batch EXCEPTION (-20002, 'Loaded rows do not match the file manifest');
  invalid_data EXCEPTION (-20003, 'Invalid rows or duplicate order keys');
  conflicting_version EXCEPTION (-20004, 'Conflicting equal-version order state');
BEGIN
  INSERT INTO ORDERS_PLATFORM.CONTROL.ATTEMPTS
    (attempt_id, batch_id, status, started_at)
  VALUES (:v_attempt, :P_BATCH_ID, 'STARTED', CURRENT_TIMESTAMP());

  IF (NOT COALESCE(REGEXP_LIKE(P_BATCH_ID, '[a-z0-9_-]{1,64}'), FALSE)) THEN
    RAISE invalid_manifest;
  END IF;
  SELECT COUNT(*), MAX(expected_files) INTO :v_n, :v_expected_files
  FROM ORDERS_PLATFORM.CONTROL.READY_BATCHES WHERE batch_id = :P_BATCH_ID;
  IF (v_n <> 1 OR v_expected_files NOT BETWEEN 1 AND 1000) THEN
    RAISE invalid_manifest;
  END IF;

  SELECT COUNT(*) INTO :v_n
  FROM ORDERS_PLATFORM.CONTROL.BATCH_FILES
  WHERE batch_id = :P_BATCH_ID
    AND (expected_rows <= 0 OR NOT REGEXP_LIKE(
      src_file,
      'dt=[0-9]{4}-[0-9]{2}-[0-9]{2}/batch=' || :P_BATCH_ID || '/part-[0-9]+[.]json'
    ));
  IF (v_n > 0) THEN RAISE invalid_manifest; END IF;
  SELECT COUNT(*) INTO :v_n
  FROM (
    SELECT src_file FROM ORDERS_PLATFORM.CONTROL.BATCH_FILES
    WHERE batch_id = :P_BATCH_ID GROUP BY src_file HAVING COUNT(*) > 1
  );
  IF (v_n > 0) THEN RAISE invalid_manifest; END IF;
  SELECT COUNT(*),
         LISTAGG('''' || src_file || '''', ',') WITHIN GROUP (ORDER BY src_file)
    INTO :v_n, :v_file_list
  FROM ORDERS_PLATFORM.CONTROL.BATCH_FILES WHERE batch_id = :P_BATCH_ID;
  IF (v_n <> v_expected_files) THEN RAISE invalid_manifest; END IF;

  SELECT COUNT(*) INTO :v_n
  FROM ORDERS_PLATFORM.CONTROL.PUBLISHED_BATCHES WHERE batch_id = :P_BATCH_ID;
  IF (v_n > 1) THEN RAISE invalid_manifest; END IF;
  IF (v_n = 1) THEN
    UPDATE ORDERS_PLATFORM.CONTROL.ATTEMPTS
    SET status = 'ALREADY_PUBLISHED', finished_at = CURRENT_TIMESTAMP()
    WHERE attempt_id = :v_attempt;
    RETURN 'ALREADY_PUBLISHED';
  END IF;

  v_copy_sql := 'COPY INTO ORDERS_PLATFORM.RAW.ORDERS_LANDING '
    || '(attempt_id, batch_id, payload, src_file, src_row, file_content_key, scanned_at) '
    || 'FROM (SELECT ''' || v_attempt || ''', ''' || P_BATCH_ID || ''', t.$1, '
    || 'REGEXP_SUBSTR(METADATA$FILENAME, '
    || '''dt=[0-9]{4}-[0-9]{2}-[0-9]{2}/batch=[a-z0-9_-]+/part-[0-9]+[.]json$''), '
    || 'METADATA$FILE_ROW_NUMBER, METADATA$FILE_CONTENT_KEY, METADATA$START_SCAN_TIME '
    || 'FROM @ORDERS_PLATFORM.EXT.ORDERS_STAGE t) '
    || 'FILES = (' || v_file_list || ') '
    || 'FILE_FORMAT = (FORMAT_NAME = ''ORDERS_PLATFORM.EXT.ORDERS_JSON'') '
    || 'ON_ERROR = ABORT_STATEMENT FORCE = TRUE PURGE = FALSE';
  EXECUTE IMMEDIATE :v_copy_sql;
  v_copy_id := SQLID;
  UPDATE ORDERS_PLATFORM.CONTROL.ATTEMPTS SET copy_query_id = :v_copy_id
  WHERE attempt_id = :v_attempt;

  SELECT COUNT(*) INTO :v_n
  FROM (
    SELECT src_file, COUNT(*) AS actual_rows
    FROM ORDERS_PLATFORM.RAW.ORDERS_LANDING
    WHERE attempt_id = :v_attempt GROUP BY src_file
  ) a
  FULL OUTER JOIN (
    SELECT src_file, expected_rows FROM ORDERS_PLATFORM.CONTROL.BATCH_FILES
    WHERE batch_id = :P_BATCH_ID
  ) m ON a.src_file = m.src_file
  WHERE a.src_file IS NULL OR m.src_file IS NULL OR a.actual_rows <> m.expected_rows;
  IF (v_n > 0) THEN RAISE incomplete_batch; END IF;

  SELECT COUNT(*) INTO :v_n
  FROM ORDERS_PLATFORM.RAW.ORDERS_TYPED
  WHERE attempt_id = :v_attempt AND NOT valid_row;
  IF (v_n > 0) THEN RAISE invalid_data; END IF;
  SELECT COUNT(*) INTO :v_n
  FROM (
    SELECT order_id FROM ORDERS_PLATFORM.RAW.ORDERS_TYPED
    WHERE attempt_id = :v_attempt GROUP BY order_id HAVING COUNT(*) > 1
  );
  IF (v_n > 0) THEN RAISE invalid_data; END IF;
  SELECT COUNT(*) INTO :v_n
  FROM (
    SELECT order_id FROM ORDERS_PLATFORM.CURATED.ORDER_STATE
    GROUP BY order_id HAVING COUNT(*) > 1
  );
  IF (v_n > 0) THEN RAISE invalid_data; END IF;

  SELECT COUNT(*) INTO :v_n
  FROM ORDERS_PLATFORM.RAW.ORDERS_TYPED s
  JOIN ORDERS_PLATFORM.CURATED.ORDER_STATE t ON s.order_id = t.order_id
  WHERE s.attempt_id = :v_attempt AND s.source_version = t.source_version
    AND (NOT EQUAL_NULL(s.is_deleted, t.is_deleted)
      OR (NOT s.is_deleted AND (
        NOT EQUAL_NULL(s.order_date, t.order_date) OR NOT EQUAL_NULL(s.amount, t.amount)
      )));
  IF (v_n > 0) THEN RAISE conflicting_version; END IF;

  BEGIN
    BEGIN TRANSACTION;
    MERGE INTO ORDERS_PLATFORM.CURATED.ORDER_STATE t
    USING (
      SELECT * FROM ORDERS_PLATFORM.RAW.ORDERS_TYPED WHERE attempt_id = :v_attempt
    ) s ON t.order_id = s.order_id
    WHEN MATCHED AND s.source_version > t.source_version THEN UPDATE SET
      source_version = s.source_version, order_date = s.order_date,
      amount = s.amount, is_deleted = s.is_deleted, source_batch_id = s.batch_id
    WHEN NOT MATCHED THEN INSERT
      (order_id, source_version, order_date, amount, is_deleted, source_batch_id)
      VALUES (s.order_id, s.source_version, s.order_date, s.amount, s.is_deleted, s.batch_id);
    INSERT INTO ORDERS_PLATFORM.CONTROL.PUBLISHED_BATCHES
    VALUES (:P_BATCH_ID, :v_attempt, CURRENT_TIMESTAMP());
    UPDATE ORDERS_PLATFORM.CONTROL.ATTEMPTS
    SET status = 'SUCCEEDED', finished_at = CURRENT_TIMESTAMP()
    WHERE attempt_id = :v_attempt;
    COMMIT;
  EXCEPTION
    WHEN STATEMENT_ERROR OR EXPRESSION_ERROR THEN
      ROLLBACK;
      RAISE;
  END;
  RETURN 'PUBLISHED';
EXCEPTION
  WHEN invalid_manifest OR incomplete_batch OR invalid_data OR conflicting_version
       OR STATEMENT_ERROR OR EXPRESSION_ERROR THEN
    UPDATE ORDERS_PLATFORM.CONTROL.ATTEMPTS
    SET status = 'FAILED', finished_at = CURRENT_TIMESTAMP(),
        error_code = :SQLCODE, error_message = :SQLERRM
    WHERE attempt_id = :v_attempt;
    RAISE;
END;
$$;
```

The dynamic SQL only inserts validated batch/file strings into fixed object names. `FILES` is explicit, so a missing file aborts rather than merely matching fewer objects. `FORCE = TRUE` is intentional **only in attempt-scoped landing**: a retry must load all files again even if an earlier attempt loaded them before business validation failed. It is not a license to force-load directly into a serving table. The durable published ledger prevents repeat publication; row versions prevent stale updates across different batches.

Per-file row checks catch partial/missing delivery, not arbitrary content tampering with identical counts. Immutable keys, producer integrity controls and an immutable trusted manifest are prerequisites; `file_content_key` provides provenance and must not be confused with a producer SHA-256 digest.

### 5.4 Register readiness and run

After the fixture upload succeeds, a trusted controller registers its manifest. In production use a separate controller identity with only the required control-table privileges, and restrict mutation of sealed manifests. This SQL illustrates that controller's write, not untrusted partner access.

As the object owner, grant the pre-created controller role the required access; assign it to the actual controller service identity through provisioning:

```sql
GRANT USAGE ON DATABASE ORDERS_PLATFORM TO ROLE ORDERS_DELIVERY_CONTROLLER;
GRANT USAGE ON SCHEMA ORDERS_PLATFORM.CONTROL TO ROLE ORDERS_DELIVERY_CONTROLLER;
GRANT USAGE ON WAREHOUSE ORDERS_INGEST_WH TO ROLE ORDERS_DELIVERY_CONTROLLER;
GRANT SELECT, INSERT ON TABLE ORDERS_PLATFORM.CONTROL.BATCH_FILES
  TO ROLE ORDERS_DELIVERY_CONTROLLER;
GRANT SELECT, INSERT ON TABLE ORDERS_PLATFORM.CONTROL.READY_BATCHES
  TO ROLE ORDERS_DELIVERY_CONTROLLER;
```

The readiness transaction below can run under that role or the lab owner. Only the pipeline owner invokes the loader.

```sql
BEGIN TRANSACTION;
INSERT INTO ORDERS_PLATFORM.CONTROL.BATCH_FILES
VALUES ('b20260320_001', 'dt=2026-03-20/batch=b20260320_001/part-0001.json', 2);
INSERT INTO ORDERS_PLATFORM.CONTROL.READY_BATCHES
VALUES ('b20260320_001', 1, CURRENT_TIMESTAMP());
COMMIT;

CALL ORDERS_PLATFORM.CONTROL.INGEST_BATCH('b20260320_001');
SELECT * FROM ORDERS_PLATFORM.CURATED.ORDERS ORDER BY order_id;
CALL ORDERS_PLATFORM.CONTROL.INGEST_BATCH('b20260320_001');
```

Expect two rows, then `ALREADY_PUBLISHED` without duplicate serving rows. Readiness registration is itself a once-only controller action; do not blindly repeat its inserts. The loader checks duplicate manifest/ready entries, but cannot infer an omitted file that the producer never declared.

### 5.5 Corrections, deletes and old backfills

Save as a new file for `b20260321_001`:

```jsonl
{"order_id":"o1001","source_version":2,"order_date":"2026-03-20","amount":"30.00","is_deleted":false}
{"order_id":"o1002","source_version":2,"is_deleted":true}
```

Upload it using section 1's command with the new key `orders/dt=2026-03-21/batch=b20260321_001/part-0001.json`. Register and publish:

```sql
BEGIN TRANSACTION;
INSERT INTO ORDERS_PLATFORM.CONTROL.BATCH_FILES
VALUES ('b20260321_001', 'dt=2026-03-21/batch=b20260321_001/part-0001.json', 2);
INSERT INTO ORDERS_PLATFORM.CONTROL.READY_BATCHES
VALUES ('b20260321_001', 1, CURRENT_TIMESTAMP());
COMMIT;
CALL ORDERS_PLATFORM.CONTROL.INGEST_BATCH('b20260321_001');
SELECT * FROM ORDERS_PLATFORM.CURATED.ORDERS ORDER BY order_id;
```

Expect only `o1001`, amount `30.00`, still with business date March 20. `o1002` remains in `ORDER_STATE` as a version-2 tombstone. Replaying version-1 rows under a new batch ID must not undo either change. A contradictory version-2 payload must fail, not win by last arrival.

After both fixture batches, this acceptance block must succeed:

```sql
EXECUTE IMMEDIATE $$
DECLARE
  n NUMBER;
  wrong_result EXCEPTION (-20005, 'Fixture acceptance failed');
BEGIN
  SELECT COUNT(*) INTO :n FROM ORDERS_PLATFORM.CURATED.ORDERS;
  IF (n <> 1) THEN RAISE wrong_result; END IF;
  SELECT COUNT(*) INTO :n FROM ORDERS_PLATFORM.CURATED.ORDERS
  WHERE order_id = 'o1001' AND amount = 30.00 AND order_date = DATE '2026-03-20';
  IF (n <> 1) THEN RAISE wrong_result; END IF;
  SELECT COUNT(*) INTO :n FROM ORDERS_PLATFORM.CURATED.ORDER_STATE
  WHERE order_id = 'o1002' AND source_version = 2 AND is_deleted;
  IF (n <> 1) THEN RAISE wrong_result; END IF;
  SELECT COUNT(*) INTO :n FROM ORDERS_PLATFORM.CONTROL.PUBLISHED_BATCHES;
  IF (n <> 2) THEN RAISE wrong_result; END IF;
  RETURN 'FIXTURES_PASSED';
END;
$$;
```

### 5.6 Schedule a single writer

After manual acceptance, run as the pipeline owner:

```sql
CREATE TASK ORDERS_PLATFORM.CONTROL.PUBLISH_READY_ORDERS
  WAREHOUSE = ORDERS_INGEST_WH
  SCHEDULE = '5 MINUTES'
  OVERLAP_POLICY = NO_OVERLAP
  USER_TASK_TIMEOUT_MS = 900000
  SUSPEND_TASK_AFTER_NUM_FAILURES = 3
AS
DECLARE
  next_batch VARCHAR;
BEGIN
  SELECT MIN(r.batch_id) INTO :next_batch
  FROM ORDERS_PLATFORM.CONTROL.READY_BATCHES r
  WHERE NOT EXISTS (
    SELECT 1 FROM ORDERS_PLATFORM.CONTROL.PUBLISHED_BATCHES p
    WHERE p.batch_id = r.batch_id
  );
  IF (next_batch IS NOT NULL) THEN
    CALL ORDERS_PLATFORM.CONTROL.INGEST_BATCH(:next_batch);
  END IF;
END;

ALTER TASK ORDERS_PLATFORM.CONTROL.PUBLISH_READY_ORDERS RESUME;

GRANT USAGE ON DATABASE ORDERS_PLATFORM TO ROLE ORDERS_BI_READER;
GRANT USAGE ON SCHEMA ORDERS_PLATFORM.CURATED TO ROLE ORDERS_BI_READER;
GRANT SELECT ON VIEW ORDERS_PLATFORM.CURATED.ORDERS TO ROLE ORDERS_BI_READER;
```

The task handles one pending batch per run, with no concurrent publication. Batch-name ordering is only a queue choice; `source_version` determines row recency. Check the arrival rate against this throughput. This task intentionally retries an unresolved failing batch and suspends after repeated failures; it does not silently skip it. Alert the owner, resolve/quarantine it explicitly, and resume.

`NO_OVERLAP` does not protect against a simultaneous manual `CALL`. Suspend the task, wait for any running execution to finish, then perform manual recovery. Do not grant unrestricted write/procedure access to parallel publishers. Integrate failure and backlog queries below with the platform's on-call monitor before enabling production schedules.

## 6. Production Acceptance, Monitoring and Trade-offs

The versioned loader is not suitable unchanged for an unversioned full snapshot. Such a feed needs its own snapshot revision, authoritative completeness scope and atomic replacement design. Do not invent versions from upload time or delete all missing keys from a partial delta. The complete production implementation here deliberately supports the explicit versioned contract in section 1.

### 6.1 Required failure tests

Test these in an isolated account before rollout; a "production-shaped" example is not production certification:

| Test | Required outcome |
| --- | --- |
| First fixture, then same batch again | Two serving orders; second call is `ALREADY_PUBLISHED`. |
| Missing manifest-listed object | `COPY` aborts; no publication ledger or serving changes. |
| Invalid JSON or a truncated file | Parsing failure or row-count mismatch; no publication. |
| Valid JSON but amount `"19.999"`, bad date, missing ID or string boolean | Batch fails validation; raw payload is retained, invalid rows are not filtered away. |
| Duplicate order ID within the batch | Fail, even if both copies appear identical; no arbitrary tie-breaker. |
| A higher-version correction and tombstone | Corrected amount is visible; deleted order is hidden but its version is retained. |
| Lower-version replay in a new batch | No stale overwrite or resurrection. |
| Equal version with different non-deleted state | Fail explicitly. |
| Failure during the publication transaction | Serving changes and published ledger both roll back. |
| Lost client response after commit | Retry returns `ALREADY_PUBLISHED`; no repeat publication. |
| Two concurrent publishers | Unsupported for this design; prevent deployment rather than claiming the ledger guarantees uniqueness. |

### 6.2 Operational SQL

```sql
SELECT batch_id, attempt_id, status, started_at, finished_at,
       copy_query_id, error_code, error_message
FROM ORDERS_PLATFORM.CONTROL.ATTEMPTS
ORDER BY started_at DESC LIMIT 100;

SELECT r.batch_id, r.ready_at,
       DATEDIFF(minute, r.ready_at, CURRENT_TIMESTAMP()) AS pending_minutes
FROM ORDERS_PLATFORM.CONTROL.READY_BATCHES r
WHERE NOT EXISTS (
  SELECT 1 FROM ORDERS_PLATFORM.CONTROL.PUBLISHED_BATCHES p
  WHERE p.batch_id = r.batch_id
)
ORDER BY r.ready_at;

SELECT attempt_id, src_file, src_row, payload
FROM ORDERS_PLATFORM.RAW.ORDERS_TYPED
WHERE NOT valid_row
ORDER BY attempt_id, src_file, src_row LIMIT 100;

SELECT name, state, scheduled_time, completed_time, error_code, error_message
FROM TABLE(ORDERS_PLATFORM.INFORMATION_SCHEMA.TASK_HISTORY(
  TASK_NAME => 'PUBLISH_READY_ORDERS',
  SCHEDULED_TIME_RANGE_START => DATEADD(hour, -24, CURRENT_TIMESTAMP()),
  RESULT_LIMIT => 100
))
ORDER BY scheduled_time DESC;
```

Alert on failed attempts/task runs, task suspension, overdue ready batches and missing deliveries. A zero backlog is not proof that a producer delivered today's batch. Retain the durable published ledger for the full replay horizon; deleting it changes retry behavior. Establish raw-attempt retention and protected deletion procedures separately from serving retention.

Use Query History for aborted `COPY` statements as well as copy history for successful loads. Measure external registration lag, native readiness-to-publication lag, p95 consumer latency, bytes scanned, queue/spill signals and whole-pipeline credits/storage/transfer. Do not resize a warehouse to fix missing notifications, incomplete delivery or duplicate keys.

For approved manual recovery, first suspend the task and confirm in Task History that no execution is still running. For a transient infrastructure failure, retry the same batch as the pipeline owner:

```sql
ALTER TASK ORDERS_PLATFORM.CONTROL.PUBLISH_READY_ORDERS SUSPEND;
-- Wait for any EXECUTING task run to finish before this call.
CALL ORDERS_PLATFORM.CONTROL.INGEST_BATCH('b20260320_001');
ALTER TASK ORDERS_PLATFORM.CONTROL.PUBLISH_READY_ORDERS RESUME;
```

For invalid business data, do not edit sealed files. Under an incident/change approval, quarantine the unpublished readiness declaration, retain its manifest and failed attempts, and deliver corrected data under a new batch ID. This is an explicit operator decision, not automatic skipping:

```sql
-- Run only after task suspension and completion of any active publisher.
DELETE FROM ORDERS_PLATFORM.CONTROL.READY_BATCHES
WHERE batch_id = 'replace_with_the_failed_batch_id'
  AND batch_id NOT IN (
    SELECT batch_id FROM ORDERS_PLATFORM.CONTROL.PUBLISHED_BATCHES
  );
```

Record the quarantine reason and replacement batch in the incident system, and resume only after the remaining queue is understood. Do not remove successful publication-ledger entries to "make the task retry."

### 6.3 Good and bad choices

| Good | Bad | Trade-off |
| --- | --- | --- |
| External table for measured occasional reads | Always ingest archives nobody reads | In-place access avoids a copy, but keeps queries dependent on external file health and layout. |
| Native serving when repeated heavy work and SLA justify it | Convert every discovered feed immediately | Faster/control-oriented serving adds ingestion, storage and freshness responsibilities. |
| Explicit file manifest and fail-closed `COPY` | `PATTERN` matches whatever happens to have arrived | More delivery coordination, but missing files cannot silently look like a complete batch. |
| Attempt-scoped `FORCE` plus a durable publication ledger | Repeated `INSERT ... SELECT` or `FORCE` into serving | Extra raw retention/attempt costs buy diagnosable retries and a controlled commit boundary. |
| Source versions and retained tombstones | Deduplicate by upload timestamp and physically forget deletes | More state, but corrections/backfills cannot silently regress current orders. |
| Stable delivery folders with partition filters | Date folders without declared partitioning or a delivery/business-date distinction | Better file pruning, at the cost of a maintained path contract. |
| Keep only useful discovery objects after promotion | Query both external and native copies without a named authority | Fewer ambiguous freshness paths and less ongoing maintenance. |

## References

- [External-table behavior and partial scan caveat](https://docs.snowflake.com/en/user-guide/tables-external-intro)
- [AWS storage integration and IAM trust](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration)
- [External-table S3 automatic refresh](https://docs.snowflake.com/en/user-guide/tables-external-s3)
- [External-table DDL](https://docs.snowflake.com/en/sql-reference/sql/create-external-table)
- [Registered files](https://docs.snowflake.com/en/sql-reference/functions/external_table_files)
- [File registration history](https://docs.snowflake.com/en/sql-reference/functions/external_table_registration_history)
- [Staged-file metadata](https://docs.snowflake.com/en/user-guide/querying-metadata)
- [COPY and its error/load options](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table)
- [COPY transformation limitations](https://docs.snowflake.com/en/user-guide/data-load-transform)
- [Tasks and overlap policy](https://docs.snowflake.com/en/sql-reference/sql/create-task)
- [S3 conditional-write enforcement](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes-enforce.html)
