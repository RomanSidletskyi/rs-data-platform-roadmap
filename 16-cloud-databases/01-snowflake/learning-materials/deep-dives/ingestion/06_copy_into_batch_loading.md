# `COPY INTO`: verified batches, automation, and recovery

**Audience:** data engineers through platform architects. **Prerequisites:** [files and delivery verification](01_files_in_object_storage.md), [Stage and storage integrations](04_stage_and_storage_integration.md), and [file-format contracts](05_file_formats_and_parsing.md). The production example uses external object storage on Azure or AWS and a shared raw stage for orders and customers. **Outcome:** automatically discover verified work, load exactly its approved files, monitor every file/table outcome, and safely reconcile uncertain retries.

`COPY INTO <table>` is Snowflake's SQL command for loading files already available in a stage. It does not know that a multi-file producer batch is complete unless the pipeline supplies that contract. It is distinct from Snowpipe: this guide uses a controlled scheduler to select **verified batch work**; Snowpipe reacts to object notifications in the next guide. For a Kafka source, see [Recipe D: load Confluent Kafka records with metadata](#recipe-d-load-confluent-kafka-records-with-metadata).

## 1. Decide what a successful batch means

```mermaid
flowchart LR
    P[Producer publishes immutable objects] --> M[Manifest published last]
    M --> V[Independent verifier reads and checks]
    V -->|VERIFIED| Q[(INGEST_BATCH + expected files)]
    T[Scheduled Snowflake Task / external orchestrator] --> Q
    T --> C[COPY exact file set]
    C --> H[File load history + batch attempt ledger]
    H --> R{Every expected file loaded or reconciled?}
    R -->|yes| D[Batch becomes LOAD_RECONCILED]
    R -->|no / uncertain| I[Hold, alert, investigate]
    C --> RAW[(Restricted raw targets)]
    D --> G{Batch quality and release gate}
    RAW --> G
    G -->|passed| DBT[Published data]
    S[Independent delivery schedule] --> A[Compare due slots with verification and release]
    Q --> A
    G --> A
```

| Evidence | It proves | It does not prove |
| --- | --- | --- |
| Storage `PUT`/finalize response | One object write was acknowledged | All source offsets/files arrived |
| Verifier `VERIFIED` | Objects match the declared delivery contract/checksums and source scope | Snowflake parsed/loaded all records |
| `COPY` result for each file | Snowflake's load outcome and row/error counts for that operation | The complete manifest set was loaded unless reconciled |
| `COPY_HISTORY` | Snowflake load metadata for files and recent statuses | Delivery completeness or business correctness |
| Raw validation / dbt tests | Defined data-quality/business rules | A missing batch that was never registered |

**Architecture choice:** if files are independently consumable and partial raw arrival is acceptable, use Snowpipe and gate downstream publication. If no file should be loaded until the **whole delivery** is verified, enqueue one verified batch and use `COPY INTO FILES = (...)` for that exact list.

## 2. Running dataset layout and target strategy

The stage is a storage entry point, not a table binding. On a shared group stage:

```text
@INGEST_DB.RAW.RAW_S3/                 # s3://<bucket>/raw/
  orders/batch-001/orders.jsonl.gz
  customers/batch-001/customers.csv
```

For Azure, a group-stage can point at a parent such as `.../<container>/landing/`, and the relative paths might be:

```text
orders/orders-0042/data/partition=0/offsets=....jsonl.gz
customers/batch-001/customers.csv
```

The stage integration must allow that group prefix; do not expand the Azure/S3 allowlist casually just so a query can use the parent. The `FILES` values in `COPY` are paths relative to the **stage URL**. When verifier keys are batch-relative, the orchestration maps them to the exact stage-relative key and stores that mapping before invoking Snowflake.

| Target pattern | Use | Trade-off |
| --- | --- | --- |
| One `VARIANT` column per dataset | Preserve semi-structured source records in raw | Simple replay/schema drift handling; typed interpretation moves downstream |
| Positional CSV into typed raw columns | Stable, tightly versioned CSV contract | Column order/header/format must be exactly right |
| Typed `COPY` transform | Direct projection/casting on ingest | Transformation is coupled to load; keep source bytes and rejected-row evidence |
| One wide table for different datasets | Avoid per-table objects | Usually mixes contracts/ownership; harder quality, replay and permissions |

`orders` and `customers` should have different targets and formats even when the stage and integration are shared.

## 3. `COPY INTO` options that change production behavior

| Option | Behavior / default | Production guidance |
| --- | --- | --- |
| `FROM @stage[/path]` | Selects a stage and optional prefix | Fully qualify stage; use the smallest contract prefix. A path is prefix matching, not an atomic-batch filter. |
| `FILES = ('...')` | Names exact staged files relative to the stage location | Best fit after manifest verification. Validate keys against an allowlisted dataset and stage prefix; never splice arbitrary manifest text into SQL. The list is bounded; split very large deliveries into deliberately reconciled chunks. |
| `PATTERN = 'regex'` | Filters candidate filenames | Useful for homogeneous file naming, not proof of completeness. A broad regex can include another dataset or batch. |
| `FILE_FORMAT` | Named format or inline parser options | Use versioned named formats; don't depend on session or stage defaults for a multi-contract stage. |
| `ON_ERROR = ABORT_STATEMENT` | Default for `COPY INTO` | Strong default for batch atomic intent; if using partial policies, record rejected/loaded counts and explicitly block batch release. A separate earlier successful file/COPY is not rolled back with a later failed command. |
| `ON_ERROR = CONTINUE` | Loads good rows and rejects bad rows | Only when partial raw ingestion is an explicit policy. Check error table/history; query success does not mean all rows were accepted. |
| `ON_ERROR = SKIP_FILE` or threshold form | Skips a file based on detected errors | File-level omission is not a complete batch. Record exact skipped file and hold reconciliation. |
| `VALIDATION_MODE` | Validates source without loading rows; supports return rows/errors modes | Preflight; cannot be combined with all copy options/mappings. Validate the exact command's documented restrictions, and still inspect the eventual load. |
| `FORCE = TRUE` | Bypasses load metadata to reload previously processed files | Not a routine retry. Can duplicate records; replay into an isolated target and reconcile/merge idempotently. |
| `PURGE = TRUE` | Removes files after successful load when supported | Avoid as default: removes replay evidence and requires cloud delete permissions. Prefer storage lifecycle with an agreed retention period. |
| `MATCH_BY_COLUMN_NAME` | Maps semi-structured/Parquet columns by name | Not compatible with a `COPY` transformation `SELECT`; empty-value behavior and case mode matter. |
| `INCLUDE_METADATA` | Maps supported file metadata into target columns | Useful for filename/scan time provenance. It is not producer event time or source offsets. |
| `SIZE_LIMIT` | Caps amount copied by the statement | Not a batch-completeness mechanism; the selected remainder must be discovered and resumed explicitly. |
| `RETURN_FAILED_ONLY` | Limits returned result rows | Use for output size only; does not alter success policy. |

Use the current [`COPY INTO table` reference](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table) for combinations and target limitations. In particular, a successful statement status alone does not mean expected rows were loaded.

## 4. Build the batch control plane

### 4.1 Tables: manifest expectations, route allowlist, attempts

These are application-owned operations tables. The verifier or trusted landing service inserts a `VERIFIED` batch only after checking its manifest, expected source scope, object readback, bytes and checksum. Never let a data producer write `VERIFIED` directly without the verifier's authority.

```sql
CREATE SCHEMA IF NOT EXISTS INGEST_DB.OPERATIONS;

CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.DATASET_ROUTE (
  DATASET              VARCHAR NOT NULL,
  CONTRACT_VERSION     NUMBER NOT NULL,
  STAGE_FQN            VARCHAR NOT NULL,
  TARGET_FQN           VARCHAR NOT NULL,
  FILE_FORMAT_FQN      VARCHAR NOT NULL,
  STAGE_PREFIX         VARCHAR NOT NULL,
  ENABLED              BOOLEAN NOT NULL,
  OWNER_TEAM           VARCHAR NOT NULL,
  UPDATED_AT           TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  COMMENT              VARCHAR
);

CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.INGEST_BATCH (
  DATASET               VARCHAR NOT NULL,
  BATCH_ID              VARCHAR NOT NULL,
  CONTRACT_VERSION      NUMBER NOT NULL,
  DELIVERY_STATUS       VARCHAR NOT NULL,
  LOAD_STATUS           VARCHAR NOT NULL DEFAULT 'READY',
  EXPECTED_FILE_COUNT   NUMBER NOT NULL,
  EXPECTED_ROW_COUNT    NUMBER NOT NULL,
  VERIFIED_AT           TIMESTAMP_LTZ NOT NULL,
  ATTEMPT_COUNT         NUMBER NOT NULL DEFAULT 0,
  CLAIMED_AT            TIMESTAMP_LTZ,
  RECONCILED_AT         TIMESTAMP_LTZ,
  LAST_QUERY_ID         VARCHAR,
  LAST_ERROR_CODE       VARCHAR,
  LAST_ERROR_MESSAGE    VARCHAR,
  CREATED_AT            TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  UPDATED_AT            TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP()
);

CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE (
  DATASET               VARCHAR NOT NULL,
  BATCH_ID              VARCHAR NOT NULL,
  STAGE_RELATIVE_PATH   VARCHAR NOT NULL,
  EXPECTED_BYTES        NUMBER NOT NULL,
  EXPECTED_ROW_COUNT    NUMBER NOT NULL,
  SHA256                VARCHAR NOT NULL,
  FILE_STATUS           VARCHAR NOT NULL DEFAULT 'EXPECTED',
  ROWS_PARSED           NUMBER,
  LOADED_ROW_COUNT      NUMBER,
  ERROR_COUNT           NUMBER,
  COPY_STATUS           VARCHAR,
  LAST_QUERY_ID         VARCHAR,
  ERROR_MESSAGE         VARCHAR,
  UPDATED_AT            TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP()
);

CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.INGEST_ATTEMPT (
  ATTEMPT_ID            NUMBER AUTOINCREMENT,
  DATASET               VARCHAR NOT NULL,
  BATCH_ID              VARCHAR NOT NULL,
  ATTEMPT_NUMBER        NUMBER NOT NULL,
  ATTEMPT_STATUS        VARCHAR NOT NULL,
  STARTED_AT            TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  FINISHED_AT           TIMESTAMP_LTZ,
  QUERY_ID              VARCHAR,
  ROWS_PARSED           NUMBER,
  ROWS_LOADED           NUMBER,
  ERROR_COUNT           NUMBER,
  ERROR_MESSAGE         VARCHAR,
  EXECUTOR              VARCHAR
);
```

Snowflake's standard-table primary/unique constraints are not a concurrency lock. Protect `(DATASET, BATCH_ID)` and `(DATASET, BATCH_ID, STAGE_RELATIVE_PATH)` uniqueness in the verifier/orchestrator transaction or task's serialization policy, and run duplicate-detection checks. Treat this queue as a durable state machine, not an enforced relational ledger by declaration alone.

### 4.2 Register known routes; never trust manifest SQL identifiers

One shared stage may cover a group prefix. Each route maps a **fixed** dataset to its fixed stage, format and target. Restrict who can modify the route table; a procedure must validate against this registry, not accept a target/table name from a manifest.

```sql
INSERT INTO INGEST_DB.OPERATIONS.DATASET_ROUTE
  (DATASET, CONTRACT_VERSION, STAGE_FQN, TARGET_FQN, FILE_FORMAT_FQN,
   STAGE_PREFIX, ENABLED, OWNER_TEAM, COMMENT)
SELECT * FROM VALUES
  ('ORDERS', 1, 'INGEST_DB.RAW.RAW_S3',
   'INGEST_DB.RAW.RAW_ORDERS', 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1',
   'orders/', TRUE, 'DATA_PLATFORM', 'S3 group-stage route'),
  ('CUSTOMERS', 1, 'INGEST_DB.RAW.RAW_S3',
   'INGEST_DB.RAW.RAW_CUSTOMERS', 'INGEST_DB.RAW.CUSTOMERS_CSV_V1',
   'customers/', TRUE, 'DATA_PLATFORM', 'S3 group-stage route');
```

For the equivalent Azure routes, set `STAGE_FQN` to the approved Azure stage and prefix to `orders/` or `customers/`. Use separate routes only when each prefix is actually within the stage's URL and integration allowlist. Restrict to specific `STAGE_FQN` values and datasets; do not make a general-purpose `COPY` procedure that accepts arbitrary SQL.

### 4.3 Register verified orders batch and exact files

This example is illustrative registration by the trusted verifier after it has already validated the producer manifest. `STAGE_RELATIVE_PATH` includes the path from the stage root. Adjust to the exact observed Azure/S3 object keys and the stage URL; compare every file to the independent manifest before inserting.

```sql
BEGIN TRANSACTION;

INSERT INTO INGEST_DB.OPERATIONS.INGEST_BATCH
  (DATASET, BATCH_ID, CONTRACT_VERSION, DELIVERY_STATUS, LOAD_STATUS,
   EXPECTED_FILE_COUNT, EXPECTED_ROW_COUNT, VERIFIED_AT)
VALUES
  ('ORDERS', 'batch-001', 1, 'VERIFIED', 'READY', 3, 30, CURRENT_TIMESTAMP());

INSERT INTO INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE
  (DATASET, BATCH_ID, STAGE_RELATIVE_PATH, EXPECTED_BYTES,
   EXPECTED_ROW_COUNT, SHA256)
VALUES
  ('ORDERS', 'batch-001', 'orders/batch-001/part-0.jsonl.gz', 1000, 10, '<sha256-0>'),
  ('ORDERS', 'batch-001', 'orders/batch-001/part-1.jsonl.gz', 1000, 10, '<sha256-1>'),
  ('ORDERS', 'batch-001', 'orders/batch-001/part-2.jsonl.gz', 1000, 10, '<sha256-2>');

COMMIT;
```

The byte/hash values above are placeholders, not measurements. A production verifier writes actual values from the manifest and cloud readback. Azure fixture `files[].key` is batch-relative, so the producer/verifier adapter must prepend the fixed dataset/batch route exactly once. Do not copy the illustrative S3 key pattern into the Azure manifest unchanged.

## 5. Full production implementation: scheduled verified-batch dispatcher

This version is a **single serialized Snowflake Task** that calls an owner-rights JavaScript stored procedure. It selects only `DELIVERY_STATUS = 'VERIFIED'` and `LOAD_STATUS = 'READY'`, uses fixed route allowlists, copies explicit expected file keys, and records attempt results. It does not load unverified batches. Run on an isolated test database first; live procedure behavior and privileges depend on your Snowflake account and must be validated before production.

### 5.1 Targets and least-privilege executor

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.RAW.RAW_ORDERS (
  PAYLOAD VARIANT,
  BATCH_ID VARCHAR NOT NULL,
  SOURCE_FILE VARCHAR NOT NULL,
  SOURCE_ROW NUMBER NOT NULL
);
CREATE TABLE IF NOT EXISTS INGEST_DB.RAW.RAW_CUSTOMERS (
  CUSTOMER_ID VARCHAR,
  CUSTOMER_NAME VARCHAR
);

USE ROLE SECURITYADMIN;
CREATE ROLE IF NOT EXISTS BATCH_COPY_EXECUTOR;

GRANT USAGE ON DATABASE INGEST_DB TO ROLE BATCH_COPY_EXECUTOR;
GRANT USAGE ON SCHEMA INGEST_DB.RAW TO ROLE BATCH_COPY_EXECUTOR;
GRANT USAGE ON SCHEMA INGEST_DB.OPERATIONS TO ROLE BATCH_COPY_EXECUTOR;
GRANT USAGE ON WAREHOUSE INGEST_WH TO ROLE BATCH_COPY_EXECUTOR;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE BATCH_COPY_EXECUTOR;
GRANT USAGE ON STAGE INGEST_DB.RAW.RAW_S3 TO ROLE BATCH_COPY_EXECUTOR;
GRANT USAGE ON FILE FORMAT INGEST_DB.RAW.ORDERS_JSONL_GZ_V1 TO ROLE BATCH_COPY_EXECUTOR;
GRANT USAGE ON FILE FORMAT INGEST_DB.RAW.CUSTOMERS_CSV_V1 TO ROLE BATCH_COPY_EXECUTOR;
GRANT INSERT ON TABLE INGEST_DB.RAW.RAW_ORDERS TO ROLE BATCH_COPY_EXECUTOR;
GRANT INSERT ON TABLE INGEST_DB.RAW.RAW_CUSTOMERS TO ROLE BATCH_COPY_EXECUTOR;
GRANT SELECT, UPDATE ON TABLE INGEST_DB.OPERATIONS.INGEST_BATCH
  TO ROLE BATCH_COPY_EXECUTOR;
GRANT SELECT, UPDATE ON TABLE INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE
  TO ROLE BATCH_COPY_EXECUTOR;
GRANT SELECT, INSERT, UPDATE ON TABLE INGEST_DB.OPERATIONS.INGEST_ATTEMPT
  TO ROLE BATCH_COPY_EXECUTOR;
GRANT CREATE PROCEDURE, CREATE TASK ON SCHEMA INGEST_DB.OPERATIONS
  TO ROLE BATCH_COPY_EXECUTOR;
```

This role cannot create integrations, stages, formats or target tables, and cannot delete cloud files. It receives only the queue-table privileges used by the procedure; do not grant broad `ALL` on the schema. A dedicated owner role should own the procedure and task. The role that owns the Task/procedure needs all privileges exercised at runtime.

`BATCH_ID`, `SOURCE_FILE` and `SOURCE_ROW` let the publication gate in §6 associate each raw orders row with the verified delivery that loaded it. This is the fresh-install schema; `CREATE TABLE IF NOT EXISTS` does not add columns to a previously created payload-only target. Use an isolated target for the exercise. In an existing deployment, migrate the columns and reconcile historical provenance or cut over to a versioned target; do not mark historical payloads as released by assigning a guessed batch ID.

### 5.2 Procedure: claim one verified batch and copy exact paths

```sql
USE ROLE BATCH_COPY_EXECUTOR;

CREATE OR REPLACE PROCEDURE INGEST_DB.OPERATIONS.SP_COPY_NEXT_VERIFIED_BATCH()
RETURNS VARCHAR
LANGUAGE JAVASCRIPT
EXECUTE AS OWNER
AS
$$
var routes = {
  ORDERS: {
    stage: "INGEST_DB.RAW.RAW_S3",
    prefix: "orders/",
    target: "INGEST_DB.RAW.RAW_ORDERS",
    format: "INGEST_DB.RAW.ORDERS_JSONL_GZ_V1",
    pathPattern: /^orders\/[A-Za-z0-9_-]+\/[A-Za-z0-9._\/=-]+\.jsonl\.gz$/,
    batchPathMatches: function(path, batchId) {
      return path.split("/")[1] === batchId;
    }
  },
  CUSTOMERS: {
    stage: "INGEST_DB.RAW.RAW_S3",
    prefix: "customers/",
    target: "INGEST_DB.RAW.RAW_CUSTOMERS",
    format: "INGEST_DB.RAW.CUSTOMERS_CSV_V1",
    pathPattern: /^customers\/[A-Za-z0-9_-]+\/[A-Za-z0-9._\/=-]+\.csv$/,
    batchPathMatches: function(path, batchId) {
      return path.split("/")[1] === batchId;
    }
  }
};

function exec(sqlText, binds) {
  return snowflake.createStatement({sqlText: sqlText, binds: binds || []}).execute();
}
function quoteLiteral(value) {
  return "'" + value.replace(/'/g, "''") + "'";
}
function observedCount(value) {
  if (value === null || value === undefined) return null;
  var count = Number(value);
  return Number.isSafeInteger(count) && count >= 0 ? count : null;
}
function addCount(total, count) {
  return total === null || count === null ? null : total + count;
}

var pending = exec(
  `SELECT DATASET, BATCH_ID, CONTRACT_VERSION, EXPECTED_FILE_COUNT,
          EXPECTED_ROW_COUNT
     FROM INGEST_DB.OPERATIONS.INGEST_BATCH
    WHERE DELIVERY_STATUS = 'VERIFIED'
      AND LOAD_STATUS = 'READY'
    ORDER BY VERIFIED_AT, DATASET, BATCH_ID
    LIMIT 1`
);
if (!pending.next()) return "NO_VERIFIED_BATCH";

var dataset = pending.getColumnValue(1);
var batchId = pending.getColumnValue(2);
var contractVersion = pending.getColumnValue(3);
var expectedFileCount = Number(pending.getColumnValue(4));
var expectedRows = Number(pending.getColumnValue(5));
var route = routes[dataset];
if (!route) throw `Dataset has no approved route: ${dataset}`;
if (contractVersion !== 1) throw `No deployed route for contract version ${contractVersion}`;
if (!/^[A-Za-z0-9_-]+$/.test(batchId)) throw "Invalid batch ID";

var claimed = exec(
  `UPDATE INGEST_DB.OPERATIONS.INGEST_BATCH
      SET LOAD_STATUS = 'CLAIMED',
          ATTEMPT_COUNT = ATTEMPT_COUNT + 1,
          CLAIMED_AT = CURRENT_TIMESTAMP(),
          UPDATED_AT = CURRENT_TIMESTAMP()
    WHERE DATASET = ? AND BATCH_ID = ?
      AND DELIVERY_STATUS = 'VERIFIED' AND LOAD_STATUS = 'READY'`,
  [dataset, batchId]
);
if (claimed.getNumRowsAffected() !== 1) return "BATCH_CLAIMED_BY_ANOTHER_RUN";

var attemptRows = exec(
  `SELECT ATTEMPT_COUNT
     FROM INGEST_DB.OPERATIONS.INGEST_BATCH
    WHERE DATASET = ? AND BATCH_ID = ?`,
  [dataset, batchId]
);
attemptRows.next();
var attemptNumber = Number(attemptRows.getColumnValue(1));
exec(
  `INSERT INTO INGEST_DB.OPERATIONS.INGEST_ATTEMPT
     (DATASET, BATCH_ID, ATTEMPT_NUMBER, ATTEMPT_STATUS, EXECUTOR)
   VALUES (?, ?, ?, 'COPY_RUNNING', CURRENT_ROLE())`,
  [dataset, batchId, attemptNumber]
);

var copyStatement = null;
var queryId = null;
try {
  var expected = exec(
    `SELECT STAGE_RELATIVE_PATH, EXPECTED_ROW_COUNT
       FROM INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE
      WHERE DATASET = ? AND BATCH_ID = ?
      ORDER BY STAGE_RELATIVE_PATH`,
    [dataset, batchId]
  );
  var files = [];
  var expectedRowsByPath = {};
  var expectedRowsFromFiles = 0;
  while (expected.next()) {
    var path = expected.getColumnValue(1);
    var count = Number(expected.getColumnValue(2));
    if (!route.pathPattern.test(path) || path.includes("..") ||
        !route.batchPathMatches(path, batchId))
      throw `Expected file is outside the approved route: ${path}`;
    if (Object.prototype.hasOwnProperty.call(expectedRowsByPath, path))
      throw `Duplicate expected file: ${path}`;
    files.push(path);
    expectedRowsByPath[path] = count;
    expectedRowsFromFiles += count;
  }
  if (files.length !== expectedFileCount || files.length === 0)
    throw "Expected file count does not match the verified batch";
  if (expectedRowsFromFiles !== expectedRows)
    throw "Expected row counts do not match the verified batch total";

  var fileList = files.map(quoteLiteral).join(", ");
  var from = `@${route.stage}`;
  var copySql = dataset === "ORDERS"
    ? `COPY INTO ${route.target} (PAYLOAD, BATCH_ID, SOURCE_FILE, SOURCE_ROW)
         FROM (SELECT $1, ${quoteLiteral(batchId)}, METADATA$FILENAME,
                      METADATA$FILE_ROW_NUMBER FROM ${from})
         FILES = (${fileList})
         FILE_FORMAT = (FORMAT_NAME = '${route.format}')
         ON_ERROR = ABORT_STATEMENT`
    : `COPY INTO ${route.target} (CUSTOMER_ID, CUSTOMER_NAME)
         FROM (SELECT $1::VARCHAR, $2::VARCHAR FROM ${from})
         FILES = (${fileList})
         FILE_FORMAT = (FORMAT_NAME = '${route.format}')
         ON_ERROR = ABORT_STATEMENT`;

  copyStatement = snowflake.createStatement({sqlText: copySql});
  var copy = copyStatement.execute();
  queryId = copyStatement.getQueryId();
  var outcomes = [];
  var matched = [];
  var rowsParsed = 0;
  var rowsLoaded = 0;
  var errors = 0;
  var outputColumns = copy.getColumnCount();
  if (outputColumns === 1) {
    if (!copy.next() || copy.getColumnValue(1) !== "Copy executed with 0 files processed." ||
        copy.next())
      throw "Unexpected COPY summary; inspect the statement result";
  } else if (outputColumns < 7) {
    throw "Unexpected COPY result shape; inspect the statement result";
  }
  while (outputColumns >= 7 && copy.next()) {
    var file = copy.getColumnValue(1);
    var status = copy.getColumnValue(2);
    var parsed = observedCount(copy.getColumnValue(3));
    var loaded = observedCount(copy.getColumnValue(4));
    var errorCount = observedCount(copy.getColumnValue(6));
    var matchingPaths = [];
    for (var i = 0; i < files.length; i++) {
      if (file === files[i] || file.endsWith("/" + files[i])) matchingPaths.push(files[i]);
    }
    if (matchingPaths.length !== 1 || matched.indexOf(matchingPaths[0]) >= 0)
      throw `COPY result does not map uniquely to an expected file: ${file}`;
    var expectedPath = matchingPaths[0];
    matched.push(expectedPath);
    outcomes.push({
      file: file,
      expectedPath: expectedPath,
      status: status,
      rowsParsed: parsed,
      rowsLoaded: loaded,
      errors: errorCount,
      firstError: copy.getColumnValue(7) || null
    });
    rowsParsed = addCount(rowsParsed, parsed);
    rowsLoaded = addCount(rowsLoaded, loaded);
    errors = addCount(errors, errorCount);
  }

  for (var j = 0; j < files.length; j++) {
    var path = files[j];
    var outcome = null;
    for (var k = 0; k < outcomes.length; k++) {
      if (outcomes[k].expectedPath === path) {
        outcome = outcomes[k];
        break;
      }
    }
    var accepted = outcome && outcome.status === "LOADED" &&
      outcome.rowsParsed === expectedRowsByPath[path] &&
      outcome.rowsLoaded === expectedRowsByPath[path] && outcome.errors === 0;
    exec(
      `UPDATE INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE
          SET FILE_STATUS = ?, ROWS_PARSED = ?, LOADED_ROW_COUNT = ?,
              ERROR_COUNT = ?, COPY_STATUS = ?, LAST_QUERY_ID = ?,
              ERROR_MESSAGE = ?, UPDATED_AT = CURRENT_TIMESTAMP()
        WHERE DATASET = ? AND BATCH_ID = ? AND STAGE_RELATIVE_PATH = ?`,
      [
        accepted ? "LOADED" : "RECONCILE_REQUIRED",
        outcome ? outcome.rowsParsed : null,
        outcome ? outcome.rowsLoaded : null,
        outcome ? outcome.errors : null,
        outcome ? outcome.status : "NOT_RETURNED",
        queryId,
        outcome ? outcome.firstError : "No per-file result returned by COPY",
        dataset, batchId, path
      ]
    );
  }

  var fileCountsMatch = true;
  var allFilesReturned = matched.length === files.length &&
    outcomes.length === files.length;
  for (var m = 0; m < outcomes.length; m++) {
    if (outcomes[m].status !== "LOADED" ||
        outcomes[m].rowsParsed !== expectedRowsByPath[outcomes[m].expectedPath] ||
        outcomes[m].rowsLoaded !== expectedRowsByPath[outcomes[m].expectedPath] ||
        outcomes[m].errors !== 0) fileCountsMatch = false;
  }
  var reconciled = allFilesReturned && fileCountsMatch && errors === 0 &&
    rowsLoaded === expectedRows;
  var finalStatus = reconciled ? "LOAD_RECONCILED" : "RECONCILE_REQUIRED";
  if (!allFilesReturned) {
    rowsParsed = rowsLoaded = errors = null;
  }

  var result = JSON.stringify({
    dataset: dataset, batchId: batchId, queryId: queryId,
    expectedFiles: files.length, returnedFiles: outcomes.length,
    expectedRows: expectedRows, rowsParsed: rowsParsed, rowsLoaded: rowsLoaded,
    errors: errors, status: finalStatus, outcomes: outcomes
  });
  exec(
    `UPDATE INGEST_DB.OPERATIONS.INGEST_ATTEMPT
        SET ATTEMPT_STATUS = ?, FINISHED_AT = CURRENT_TIMESTAMP(),
            QUERY_ID = ?, ROWS_PARSED = ?, ROWS_LOADED = ?, ERROR_COUNT = ?
      WHERE DATASET = ? AND BATCH_ID = ? AND ATTEMPT_NUMBER = ?`,
    [finalStatus, queryId, rowsParsed, rowsLoaded, errors, dataset, batchId, attemptNumber]
  );
  exec(
    `UPDATE INGEST_DB.OPERATIONS.INGEST_BATCH
        SET LOAD_STATUS = ?,
            LAST_QUERY_ID = ?,
            LAST_ERROR_CODE = NULL,
            LAST_ERROR_MESSAGE = NULL,
            RECONCILED_AT = IFF(? = 'LOAD_RECONCILED', CURRENT_TIMESTAMP(), NULL),
            UPDATED_AT = CURRENT_TIMESTAMP()
      WHERE DATASET = ? AND BATCH_ID = ?`,
    [finalStatus, queryId, finalStatus, dataset, batchId]
  );
  return result;
} catch (err) {
  var queryIdNote = "";
  if (!queryId && copyStatement) {
    try {
      queryId = copyStatement.getQueryId();
    } catch (queryIdError) {
      queryIdNote = " COPY query ID lookup failed: " + String(queryIdError);
    }
    if (!queryId) queryIdNote += " COPY query ID unavailable.";
  }
  var errorMessage = (String(err) + queryIdNote).slice(0, 4000);
  var errorCode = err && err.code ? String(err.code) : null;
  exec(
    `UPDATE INGEST_DB.OPERATIONS.INGEST_BATCH
        SET LOAD_STATUS = 'RECONCILE_REQUIRED',
            LAST_QUERY_ID = ?, LAST_ERROR_CODE = ?, LAST_ERROR_MESSAGE = ?,
            UPDATED_AT = CURRENT_TIMESTAMP()
      WHERE DATASET = ? AND BATCH_ID = ?`,
    [queryId, errorCode, errorMessage, dataset, batchId]
  );
  exec(
    `UPDATE INGEST_DB.OPERATIONS.INGEST_ATTEMPT
        SET ATTEMPT_STATUS = 'RECONCILE_REQUIRED',
            FINISHED_AT = CURRENT_TIMESTAMP(),
            QUERY_ID = ?, ERROR_MESSAGE = ?
      WHERE DATASET = ? AND BATCH_ID = ? AND ATTEMPT_NUMBER = ?`,
    [queryId, errorMessage, dataset, batchId, attemptNumber]
  );
  throw err;
}
$$;
```

**Important review before adapting this code:** restrict the `routes` map to deployment-owned constants and extend it only through code review; validate every file key against the verifier record, configured stage prefix and file format. The example reports a batch as reconciled only when each expected key appears once in `COPY` output with `LOADED`, no row errors and the expected parsed and loaded counts. Previously loaded files can be absent, skipped, or represented only by Snowflake's `0 files processed` summary. None is new success; missing file results retain `NULL` counts and require reconciliation.

For the Azure group stage, use the same dispatcher logic but deploy the following environment-specific route map **instead of** the S3 map above. The expected paths must match the Azure stage URL root and the independently verified manifest keys after the adapter has prepended the dataset/batch path:

```javascript
var routes = {
  ORDERS: {
    stage: "INGEST_DB.RAW.RAW_AZURE",
    prefix: "orders/",
    target: "INGEST_DB.RAW.RAW_ORDERS",
    format: "INGEST_DB.RAW.ORDERS_JSONL_GZ_V1",
    pathPattern: /^orders\/[A-Za-z0-9_-]+\/data\/partition=[0-9]+\/offsets=[0-9]+-[0-9]+\.jsonl\.gz$/,
    batchPathMatches: function(path, batchId) {
      return path.split("/")[1] === batchId;
    }
  },
  CUSTOMERS: {
    stage: "INGEST_DB.RAW.RAW_AZURE",
    prefix: "customers/",
    target: "INGEST_DB.RAW.RAW_CUSTOMERS",
    format: "INGEST_DB.RAW.CUSTOMERS_CSV_V1",
    pathPattern: /^customers\/[A-Za-z0-9_-]+\/customers\.csv$/,
    batchPathMatches: function(path, batchId) {
      return path.split("/")[1] === batchId;
    }
  }
};
```

For the existing Azure orders fixture with batch ID `orders-0042`, a manifest-relative key such as `data/partition=0/offsets=000000000000-000000000009.jsonl.gz` must be mapped to `orders/orders-0042/data/partition=0/offsets=000000000000-000000000009.jsonl.gz` when `RAW_AZURE` points to `.../landing/`. A format/route adapter should construct and validate that path; never concatenate an arbitrary manifest string into a target name.

Stored procedure and load-result column behavior must be tested against your account/driver version before deployment. If a `COPY` completes and the procedure fails before recording its outcome, do **not** blindly reset the batch to `READY`: inspect the recorded query ID, table's `COPY_HISTORY` and target state, then reconcile or replay into an isolated target. `COPY INTO` plus a later status update is not a distributed transaction with the operations tables or cloud manifest.

`CLAIMED` is a lease-like diagnostic state, not proof that a query is still running. The sample deliberately does not auto-reset stale claims. An operator first checks the attempt/query history and target `COPY_HISTORY`; if no load was submitted, they can return the batch to `READY`, otherwise they set it to `RECONCILE_REQUIRED` and repair the file ledger from Snowflake evidence before retrying. A safe fail-closed stale-claim escalation is:

```sql
UPDATE INGEST_DB.OPERATIONS.INGEST_BATCH
   SET LOAD_STATUS = 'RECONCILE_REQUIRED',
       LAST_ERROR_MESSAGE = 'Stale CLAIMED state; operator reconciliation required',
       UPDATED_AT = CURRENT_TIMESTAMP()
 WHERE DATASET = '<approved-dataset>'
   AND BATCH_ID = '<verified-batch-id>'
   AND LOAD_STATUS = 'CLAIMED'
   AND CLAIMED_AT < DATEADD('minute', -15, CURRENT_TIMESTAMP());
```

Do not run that update while a task/query may still be executing. The example grants the procedure owner the operational writes; do not expose a manual “reset to READY” action to producers.

### 5.3 Schedule discovery so new verified batches are picked automatically

```sql
CREATE TASK INGEST_DB.OPERATIONS.TSK_COPY_VERIFIED_BATCHES
  WAREHOUSE = INGEST_WH
  SCHEDULE = '1 MINUTE'
  USER_TASK_TIMEOUT_MS = 300000
  SUSPEND_TASK_AFTER_NUM_FAILURES = 5
  OVERLAP_POLICY = NO_OVERLAP
  QUERY_TAG = 'INGEST/VERIFIED_COPY'
  COMMENT = 'Poll verifier-owned queue and copy one ready batch'
AS
  CALL INGEST_DB.OPERATIONS.SP_COPY_NEXT_VERIFIED_BATCH();

ALTER TASK INGEST_DB.OPERATIONS.TSK_COPY_VERIFIED_BATCHES RESUME;
```

Tasks are created suspended. `RESUME` starts scheduled execution; `NO_OVERLAP` serializes task runs for this queue. Each invocation processes at most one batch, so a long backlog drains at the task cadence; increase safely only after measuring warehouse/queue behavior or implement a bounded multi-batch dispatcher. `SUSPEND_TASK_AFTER_NUM_FAILURES` is a safety circuit-breaker, not an alert subscription; monitor task history and notification configuration. Serverless tasks are an alternative, but require the relevant account configuration and cost measurement.

**What automatically discovers a new file?** The producer/verifier publishes `INGEST_BATCH` and `INGEST_EXPECTED_FILE` rows only after it has verified a newly arrived manifest. The scheduled task sees that new eligible batch on its next run. Snowflake does not scan a bucket or infer a complete delivery from the mere existence of a file in this architecture.

### 5.4 Register customers and extend safely

For the group stage, add a fixed customer route, create the target, register the customers CSV format, and insert a verified customer batch with exact stage-relative file paths/bytes/hash/counts. The same scheduled dispatcher can then process `CUSTOMERS` through the allowlisted branch:

```sql
INSERT INTO INGEST_DB.OPERATIONS.DATASET_ROUTE
  (DATASET, CONTRACT_VERSION, STAGE_FQN, TARGET_FQN, FILE_FORMAT_FQN,
   STAGE_PREFIX, ENABLED, OWNER_TEAM)
VALUES
  ('CUSTOMERS', 1, 'INGEST_DB.RAW.RAW_S3',
   'INGEST_DB.RAW.RAW_CUSTOMERS', 'INGEST_DB.RAW.CUSTOMERS_CSV_V1',
   'customers/', TRUE, 'DATA_PLATFORM');
```

The procedure's static `routes.CUSTOMERS` entry must be deployed with that registry route. Do not let a manifest inject `TARGET_FQN` or format name. For Azure, provision the group stage and cloud allowlist as in the [Stage guide](04_stage_and_storage_integration.md#88-one-integration-with-several-non-adjacent-locations), then register its exact relative file keys.

If a single Task invocation should drain both datasets, alter the procedure to loop over a bounded ordered batch list and apply the same static route/reconciliation rules per batch. Do not set overlapping parent/child tasks to run concurrently against the same unguarded ledger.

## 6. Production monitoring, alerting, and debugging

The loader, the delivery clock, and the publication gate answer different questions. At 10:16, a one-minute task may have run 16 times successfully and returned `NO_VERIFIED_BATCH` every time. If the 10:00 delivery was due for verification by 10:10, this is a delivery incident, not a healthy pipeline. Conversely, if 29 of 30 records are already in raw, it is a load/reconciliation incident: calling the source team to resend the entire batch can create duplicates. See [production examples and trade-offs](#68-what-production-teams-do-and-which-design-to-choose) for why these signals are separate.

### 6.1 Choose the signals and their owners

| Operator question | Evidence and example threshold | First responder / recovery signal |
| --- | --- | --- |
| Did the delivery arrive **and verify**? | Slot exists independently of `INGEST_BATCH`; no verified batch after the 10:10 deadline. The verifier's own log distinguishes no manifest from rejected manifest, missing objects, checksum mismatch or read failure. | Source owner first, verifier owner if the objects exist. Clear the source symptom when that slot is verified; record the missed deadline even if it arrives later. |
| Did the platform pick up ready work? | `READY` at least 5 minutes after `VERIFIED_AT`, or `CLAIMED` at least 10 minutes after claim. The sample task copies one batch a minute and has a five-minute timeout. | Data platform. Check task state, backlog and warehouse queueing; a stale claim is not permission to start another copy. |
| Did Snowflake load exactly the verified objects? | `RECONCILE_REQUIRED`, an unconfirmed file, or any mismatch in parsed/loaded/error counts. One error is sufficient for the strict route; zero *reported* errors without a file result is not proof. | Data platform; loop in the producer for a content defect. Close after documented manifest/file/row reconciliation, not after a green retry. |
| Can consumers use the batch? | End-to-end deadline at 10:20, and a distinct quality result. A file can be fully loaded and still contain duplicate order IDs. | Data product owner for business quality; platform for a stalled publisher. Close the consumer incident when released or explicitly superseded, not when raw rows appear. |
| Is the monitor itself running? | From outside the task/alert's failure domain, check recent completed runs or a canary, schedule coverage, and notification receipt. A suspended task emits no new failures. | Data platform. Missing telemetry is a separate alert, not a zero-failure measurement. |

Example objectives for an hourly feed: **99.5%** of due slots verified by the source deadline and **99%** released by the consumer deadline over a rolling 30 days. Count one slot once, not once per attempt or file. Measure verification and release on their own deadline clocks; monitor the oldest queued work and time from verification to reconciliation separately. Route a reconciliation or quality defect before the consumer deadline to a ticket or the owning team; page the platform on-call when a critical consumer deadline is breached. Agree on these thresholds with the consumer; neither five minutes nor a given row count is a universal SLA.

For sparse sources, absence can be legitimate. Agree on an explicit empty-delivery marker or an independently sampled source heartbeat/offset checkpoint; do not make the mere absence of a manifest mean "zero rows." For the Kafka recipe, use a per-topic/partition source cut or published watermark and compare it with downstream progress. A `MAX(event_time)` over accepted rows can look current while an older partition is missing; a Kafka offset range is not by itself a record count. The scheduled orders example below expects a nonempty delivery in each registered slot.

### 6.2 Reference implementation: schedule, reconcile, then publish

#### Step 1: Register expectations before files exist

The source scheduler or data contract service writes these rows, **not** the verifier's manifest-arrival handler. Use stable IDs shared with the verifier, a single authorized writer, and a uniqueness check on `(DATASET, BATCH_ID)`. A real scheduler materializes future slots in advance and runs an independent coverage check against the calendar; a broken schedule writer must not make all SLIs look healthy. Contract cancellations or no-data acknowledgements require explicit, auditable source decisions, not deletion of overdue rows.

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.INGEST_DELIVERY_EXPECTATION (
  DATASET VARCHAR NOT NULL,
  BATCH_ID VARCHAR NOT NULL,
  VERIFY_DUE_AT TIMESTAMP_LTZ NOT NULL,
  RELEASE_DUE_AT TIMESTAMP_LTZ NOT NULL
);

-- Once in an isolated lab, before registering batch-001 in §4.3.
-- Leave batch-missing unregistered in INGEST_BATCH.
INSERT INTO INGEST_DB.OPERATIONS.INGEST_DELIVERY_EXPECTATION
  (DATASET, BATCH_ID, VERIFY_DUE_AT, RELEASE_DUE_AT)
SELECT 'ORDERS', 'batch-001', DATEADD('minute', 10, CURRENT_TIMESTAMP()),
       DATEADD('minute', 20, CURRENT_TIMESTAMP())
UNION ALL
SELECT 'ORDERS', 'batch-missing', DATEADD('minute', -15, CURRENT_TIMESTAMP()),
       DATEADD('minute', -5, CURRENT_TIMESTAMP());
```

In the deployed schedule, supply absolute times with a time zone and ensure `VERIFY_DUE_AT <= RELEASE_DUE_AT`. Retain the first successful verification and release timestamps, not the most recent retry. Off-cycle backfills use separately declared expectations and should not satisfy a live slot merely by landing rows on the same date.

#### Step 2: Publish only a reconciled orders batch that passes quality checks

Use the orders provenance columns from §5.1. In this example the contract is one row per order with a nonblank string `order_id`; a stream of order updates would instead deduplicate on event identity. The publisher checks the actual raw rows for this exact batch, not just the task state or a table-wide count. Run the table and view DDL as the schema owner or a deployment role with access to the underlying objects. The loader and producer have no write permission on the publication table.

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.COPY_ORDERS_PUBLICATION (
  BATCH_ID VARCHAR NOT NULL,
  QUALITY_STATUS VARCHAR NOT NULL,
  CHECKED_AT TIMESTAMP_LTZ NOT NULL,
  RELEASED_AT TIMESTAMP_LTZ
);

CREATE VIEW IF NOT EXISTS INGEST_DB.RAW.V_COPY_ORDERS_RELEASED AS
SELECT R.BATCH_ID, R.SOURCE_FILE, R.SOURCE_ROW, R.PAYLOAD
FROM INGEST_DB.RAW.RAW_ORDERS R
WHERE EXISTS (
  SELECT 1
  FROM INGEST_DB.OPERATIONS.COPY_ORDERS_PUBLICATION P
  WHERE P.BATCH_ID = R.BATCH_ID
    AND P.QUALITY_STATUS = 'PASSED'
    AND P.RELEASED_AT IS NOT NULL
);
```

Have a role administrator create the publisher role and assign it to the authorized deployment principal. Apply the grants below through the appropriate object owners or a grant administrator; then create the task **as the publisher role** so it runs with those privileges.

```sql
CREATE ROLE IF NOT EXISTS COPY_ORDERS_PUBLISHER;
GRANT USAGE ON DATABASE INGEST_DB TO ROLE COPY_ORDERS_PUBLISHER;
GRANT USAGE ON SCHEMA INGEST_DB.RAW TO ROLE COPY_ORDERS_PUBLISHER;
GRANT USAGE, CREATE TASK ON SCHEMA INGEST_DB.OPERATIONS TO ROLE COPY_ORDERS_PUBLISHER;
GRANT USAGE ON WAREHOUSE INGEST_WH TO ROLE COPY_ORDERS_PUBLISHER;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE COPY_ORDERS_PUBLISHER;
GRANT SELECT ON TABLE INGEST_DB.RAW.RAW_ORDERS TO ROLE COPY_ORDERS_PUBLISHER;
GRANT SELECT ON TABLE INGEST_DB.OPERATIONS.INGEST_BATCH TO ROLE COPY_ORDERS_PUBLISHER;
GRANT SELECT, INSERT ON TABLE INGEST_DB.OPERATIONS.COPY_ORDERS_PUBLICATION
  TO ROLE COPY_ORDERS_PUBLISHER;
```

```sql
USE ROLE COPY_ORDERS_PUBLISHER;

CREATE TASK INGEST_DB.OPERATIONS.TSK_PUBLISH_COPY_ORDERS
  WAREHOUSE = INGEST_WH
  SCHEDULE = '1 MINUTE'
  OVERLAP_POLICY = NO_OVERLAP
AS
MERGE INTO INGEST_DB.OPERATIONS.COPY_ORDERS_PUBLICATION P
USING (
  WITH pending AS (
    SELECT B.BATCH_ID, B.EXPECTED_ROW_COUNT
    FROM INGEST_DB.OPERATIONS.INGEST_BATCH B
    WHERE B.DATASET = 'ORDERS'
      AND B.DELIVERY_STATUS = 'VERIFIED'
      AND B.LOAD_STATUS = 'LOAD_RECONCILED'
      AND NOT EXISTS (
        SELECT 1 FROM INGEST_DB.OPERATIONS.COPY_ORDERS_PUBLICATION Q
        WHERE Q.BATCH_ID = B.BATCH_ID
      )
    ORDER BY B.RECONCILED_AT, B.BATCH_ID
    LIMIT 10
  ), counts AS (
    SELECT B.BATCH_ID, B.EXPECTED_ROW_COUNT, COUNT(R.BATCH_ID) AS RAW_ROWS,
           COUNT(DISTINCT IFF(TYPEOF(R.PAYLOAD:order_id) = 'VARCHAR',
                NULLIF(TRIM(R.PAYLOAD:order_id::STRING), ''), NULL)) AS DISTINCT_ORDER_IDS
    FROM pending B
    LEFT JOIN INGEST_DB.RAW.RAW_ORDERS R ON R.BATCH_ID = B.BATCH_ID
    GROUP BY B.BATCH_ID, B.EXPECTED_ROW_COUNT
  )
  SELECT BATCH_ID,
         (RAW_ROWS > 0 AND RAW_ROWS = EXPECTED_ROW_COUNT
           AND DISTINCT_ORDER_IDS = RAW_ROWS) AS QUALITY_PASSED,
         CURRENT_TIMESTAMP() AS CHECKED_AT
  FROM counts
) S
ON P.BATCH_ID = S.BATCH_ID
WHEN NOT MATCHED THEN INSERT (BATCH_ID, QUALITY_STATUS, CHECKED_AT, RELEASED_AT)
  VALUES (S.BATCH_ID, IFF(S.QUALITY_PASSED, 'PASSED', 'FAILED'),
          S.CHECKED_AT, IFF(S.QUALITY_PASSED, S.CHECKED_AT, NULL));

ALTER TASK INGEST_DB.OPERATIONS.TSK_PUBLISH_COPY_ORDERS RESUME;
```

Grant consumers `SELECT` on the release view, **not** on `RAW_ORDERS` or the ledger. Treat raw rows for a released batch as immutable. This task is the publication table's single writer: a repeated run does not publish the same batch again, and failed checks remain recorded instead of being retried indefinitely. For a corrected delivery, assign a new immutable batch ID, link it to the original in the incident/replay record, and design any consumer replacement or merge explicitly. This example does not remap the original slot, erase its SLO miss, or replace previously released rows. Run the monitoring-view DDL in Step 3 as the deployment role, not the publisher.

#### Step 3: Build the monitor from the expectation side

```sql
CREATE VIEW IF NOT EXISTS INGEST_DB.OPERATIONS.V_COPY_ORDERS_MONITOR AS
WITH files AS (
  SELECT BATCH_ID, COUNT(*) AS FILE_RECORDS,
         COUNT_IF(FILE_STATUS = 'LOADED') AS CONFIRMED_FILES,
         COUNT(ROWS_PARSED) AS FILES_WITH_PARSED_COUNT,
         COUNT(LOADED_ROW_COUNT) AS FILES_WITH_LOADED_COUNT,
         COUNT(ERROR_COUNT) AS FILES_WITH_ERROR_COUNT,
         SUM(ROWS_PARSED) AS ROWS_PARSED,
         SUM(LOADED_ROW_COUNT) AS ROWS_LOADED,
         SUM(ERROR_COUNT) AS REJECTED_ROWS
  FROM INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE
  WHERE DATASET = 'ORDERS'
  GROUP BY BATCH_ID
), deliveries AS (
  SELECT E.DATASET, E.BATCH_ID, E.VERIFY_DUE_AT, E.RELEASE_DUE_AT,
         B.VERIFIED_AT, B.LOAD_STATUS, B.CLAIMED_AT, B.RECONCILED_AT,
         B.ATTEMPT_COUNT, B.LAST_QUERY_ID, B.EXPECTED_FILE_COUNT, B.EXPECTED_ROW_COUNT,
         P.QUALITY_STATUS, P.RELEASED_AT,
         IFF(B.BATCH_ID IS NULL, NULL, COALESCE(F.CONFIRMED_FILES, 0)) AS CONFIRMED_FILES,
         IFF(F.FILE_RECORDS = B.EXPECTED_FILE_COUNT
             AND F.FILES_WITH_PARSED_COUNT = F.FILE_RECORDS, F.ROWS_PARSED, NULL) AS ROWS_PARSED,
         IFF(F.FILE_RECORDS = B.EXPECTED_FILE_COUNT
             AND F.FILES_WITH_LOADED_COUNT = F.FILE_RECORDS, F.ROWS_LOADED, NULL) AS ROWS_LOADED,
         IFF(F.FILE_RECORDS = B.EXPECTED_FILE_COUNT
             AND F.FILES_WITH_ERROR_COUNT = F.FILE_RECORDS, F.REJECTED_ROWS, NULL) AS REJECTED_ROWS
  FROM INGEST_DB.OPERATIONS.INGEST_DELIVERY_EXPECTATION E
  LEFT JOIN INGEST_DB.OPERATIONS.INGEST_BATCH B
    ON B.DATASET = E.DATASET AND B.BATCH_ID = E.BATCH_ID
   AND B.DELIVERY_STATUS = 'VERIFIED'
  LEFT JOIN files F ON F.BATCH_ID = B.BATCH_ID
  LEFT JOIN INGEST_DB.OPERATIONS.COPY_ORDERS_PUBLICATION P ON P.BATCH_ID = B.BATCH_ID
  WHERE E.DATASET = 'ORDERS'
)
SELECT D.*,
       CASE
         WHEN RELEASED_AT IS NOT NULL THEN NULL
         WHEN VERIFIED_AT IS NULL AND CURRENT_TIMESTAMP() >= VERIFY_DUE_AT
           THEN 'DELIVERY_NOT_VERIFIED'
         WHEN LOAD_STATUS = 'RECONCILE_REQUIRED' THEN 'RECONCILIATION_REQUIRED'
         WHEN QUALITY_STATUS = 'FAILED' THEN 'QUALITY_FAILED'
         WHEN LOAD_STATUS = 'READY' AND CURRENT_TIMESTAMP() >= DATEADD('minute', 5, VERIFIED_AT)
           THEN 'QUEUE_STALLED'
         WHEN LOAD_STATUS = 'CLAIMED' AND CURRENT_TIMESTAMP() >= DATEADD('minute', 10, CLAIMED_AT)
           THEN 'CLAIM_STALE'
         WHEN CURRENT_TIMESTAMP() >= RELEASE_DUE_AT THEN 'RELEASE_OVERDUE'
       END AS ISSUE_CODE,
       RELEASED_AT IS NULL AND CURRENT_TIMESTAMP() >= RELEASE_DUE_AT AS CONSUMER_OVERDUE
FROM deliveries D;

SELECT BATCH_ID, ISSUE_CODE, CONSUMER_OVERDUE, LOAD_STATUS, QUALITY_STATUS,
       EXPECTED_FILE_COUNT, CONFIRMED_FILES, EXPECTED_ROW_COUNT,
       ROWS_PARSED, ROWS_LOADED, REJECTED_ROWS, LAST_QUERY_ID
FROM INGEST_DB.OPERATIONS.V_COPY_ORDERS_MONITOR
ORDER BY VERIFY_DUE_AT DESC;
```

`NULL` means total evidence is unavailable, including when a `COPY` result omits a file. `CONFIRMED_FILES = 0` for a verified batch means no files have been positively confirmed, not that zero rows exist in raw. File counters describe the current ledger evidence, not the sum of all attempts. The view is scoped to scheduled orders; use the underlying ledger for ad hoc loads and independently flag unexpected **scheduled** registrations with no matching slot.

```sql
WITH due AS (
  SELECT VERIFIED_AT <= VERIFY_DUE_AT AS VERIFIED_ON_TIME,
         RELEASED_AT <= RELEASE_DUE_AT AS RELEASED_ON_TIME,
         VERIFY_DUE_AT BETWEEN DATEADD('day', -30, CURRENT_TIMESTAMP())
                           AND CURRENT_TIMESTAMP() AS VERIFICATION_DUE,
         RELEASE_DUE_AT BETWEEN DATEADD('day', -30, CURRENT_TIMESTAMP())
                            AND CURRENT_TIMESTAMP() AS RELEASE_DUE
  FROM INGEST_DB.OPERATIONS.V_COPY_ORDERS_MONITOR
)
SELECT COUNT(IFF(VERIFICATION_DUE, 1, NULL)) AS VERIFICATION_SLOTS_DUE,
       COUNT(IFF(RELEASE_DUE, 1, NULL)) AS RELEASE_SLOTS_DUE,
       COUNT(IFF(VERIFICATION_DUE AND VERIFIED_ON_TIME, 1, NULL))
         / NULLIF(COUNT(IFF(VERIFICATION_DUE, 1, NULL)), 0) AS VERIFIED_ON_TIME_RATIO,
       COUNT(IFF(RELEASE_DUE AND RELEASED_ON_TIME, 1, NULL))
         / NULLIF(COUNT(IFF(RELEASE_DUE, 1, NULL)), 0) AS RELEASED_ON_TIME_RATIO
FROM due;
```

A due slot with no verification or release counts as a miss, not as an excluded row. An empty denominator has no SLI value. Keep this dashboard query independent of the dispatcher; use retention/archiving for historical slots at scale and keep unresolved incidents visible.

### 6.3 Reference alert: from signal to notification and recovery

This Snowflake-native implementation scans every five minutes and uses email to exercise the full route. A **scheduled** alert is required: crossing a deadline may not insert any new row. Use a monitoring warehouse separate from the loader where possible so a saturated load warehouse does not also delay detection. Manage it as a different role from the operator who can replay or publish.

An administrator with `CREATE INTEGRATION` creates the notification integration after verifying the recipient address for a Snowflake user in this account. Replace the example address in **both** places below with that verified address. The schema owner creates the send ledger and pending-notice view. Use an existing `MONITOR_WH` or provision a small auto-suspending warehouse for the lab. Like the publisher role, assign the alert owner role to the authorized deployment principal; it needs no raw or verifier writes.

```sql
CREATE NOTIFICATION INTEGRATION COPY_ORDERS_OPS_EMAIL
  TYPE = EMAIL
  ENABLED = TRUE
  ALLOWED_RECIPIENTS = ('ops@example.com');

CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.COPY_ORDERS_NOTICE (
  BATCH_ID VARCHAR NOT NULL,
  ISSUE_CODE VARCHAR NOT NULL,
  SEVERITY VARCHAR NOT NULL,
  ACCEPTED_AT TIMESTAMP_LTZ NOT NULL
);

CREATE VIEW IF NOT EXISTS INGEST_DB.OPERATIONS.V_COPY_ORDERS_PENDING_NOTICE AS
WITH issues AS (
  SELECT BATCH_ID, ISSUE_CODE, IFF(CONSUMER_OVERDUE, 'PAGE', 'WARN') AS SEVERITY,
         CONSUMER_OVERDUE, RELEASE_DUE_AT, LAST_QUERY_ID, ROWS_LOADED, EXPECTED_ROW_COUNT
  FROM INGEST_DB.OPERATIONS.V_COPY_ORDERS_MONITOR
  WHERE ISSUE_CODE IS NOT NULL
)
SELECT I.*
FROM issues I
WHERE NOT EXISTS (
  SELECT 1 FROM INGEST_DB.OPERATIONS.COPY_ORDERS_NOTICE N
  WHERE N.BATCH_ID = I.BATCH_ID AND N.ISSUE_CODE = I.ISSUE_CODE AND N.SEVERITY = I.SEVERITY
);
```

```sql
CREATE ROLE IF NOT EXISTS COPY_ORDERS_ALERT_OWNER;
GRANT USAGE ON DATABASE INGEST_DB TO ROLE COPY_ORDERS_ALERT_OWNER;
GRANT USAGE, CREATE PROCEDURE, CREATE ALERT ON SCHEMA INGEST_DB.OPERATIONS
  TO ROLE COPY_ORDERS_ALERT_OWNER;
GRANT USAGE ON WAREHOUSE MONITOR_WH TO ROLE COPY_ORDERS_ALERT_OWNER;
GRANT EXECUTE ALERT ON ACCOUNT TO ROLE COPY_ORDERS_ALERT_OWNER;
GRANT USAGE ON INTEGRATION COPY_ORDERS_OPS_EMAIL TO ROLE COPY_ORDERS_ALERT_OWNER;
GRANT SELECT ON VIEW INGEST_DB.OPERATIONS.V_COPY_ORDERS_PENDING_NOTICE
  TO ROLE COPY_ORDERS_ALERT_OWNER;
GRANT INSERT ON TABLE INGEST_DB.OPERATIONS.COPY_ORDERS_NOTICE
  TO ROLE COPY_ORDERS_ALERT_OWNER;
```

```sql
USE ROLE COPY_ORDERS_ALERT_OWNER;

CREATE PROCEDURE INGEST_DB.OPERATIONS.SP_NOTIFY_COPY_ORDERS()
RETURNS NUMBER
LANGUAGE SQL
EXECUTE AS OWNER
AS
$$
DECLARE
  pending RESULTSET;
  batch_key VARCHAR;
  issue_key VARCHAR;
  severity_key VARCHAR;
  subject_line VARCHAR;
  body_text VARCHAR;
  accepted BOOLEAN;
  sent_count NUMBER DEFAULT 0;
  dispatch_failed EXCEPTION (-20001, 'Orders notification was not accepted');
BEGIN
  pending := (
    SELECT BATCH_ID, ISSUE_CODE, SEVERITY, LAST_QUERY_ID, ROWS_LOADED, EXPECTED_ROW_COUNT
    FROM INGEST_DB.OPERATIONS.V_COPY_ORDERS_PENDING_NOTICE
    ORDER BY CONSUMER_OVERDUE DESC, RELEASE_DUE_AT, BATCH_ID
    LIMIT 20
  );
  FOR incident IN pending DO
    batch_key := incident.BATCH_ID;
    issue_key := incident.ISSUE_CODE;
    severity_key := incident.SEVERITY;
    subject_line := severity_key || ' ORDERS ' || issue_key || ' ' || batch_key;
    body_text := 'Owner: DATA_PLATFORM. See COPY runbook §6.4 and V_COPY_ORDERS_MONITOR.'
      || ' Rows loaded/expected: ' || COALESCE(TO_VARCHAR(incident.ROWS_LOADED), 'unknown')
      || '/' || COALESCE(TO_VARCHAR(incident.EXPECTED_ROW_COUNT), 'unknown')
      || '. COPY query ID: ' || COALESCE(incident.LAST_QUERY_ID, 'unavailable');
    CALL SYSTEM$SEND_EMAIL('COPY_ORDERS_OPS_EMAIL', 'ops@example.com',
                           :subject_line, :body_text) INTO :accepted;
    IF (accepted IS NULL OR NOT accepted) THEN
      RAISE dispatch_failed;
    END IF;
    INSERT INTO INGEST_DB.OPERATIONS.COPY_ORDERS_NOTICE
      VALUES (:batch_key, :issue_key, :severity_key, CURRENT_TIMESTAMP());
    sent_count := sent_count + 1;
  END FOR;
  RETURN sent_count;
END;
$$;

CREATE ALERT INGEST_DB.OPERATIONS.ALRT_COPY_ORDERS
  WAREHOUSE = MONITOR_WH
  SCHEDULE = '5 MINUTE'
  IF (EXISTS (
    SELECT 1 FROM INGEST_DB.OPERATIONS.V_COPY_ORDERS_PENDING_NOTICE
  ))
  THEN CALL INGEST_DB.OPERATIONS.SP_NOTIFY_COPY_ORDERS();

ALTER ALERT INGEST_DB.OPERATIONS.ALRT_COPY_ORDERS RESUME;
```

- **Trigger and route:** `batch-missing` has no queue row, but produces `DELIVERY_NOT_VERIFIED` and `PAGE` because its consumer deadline has also elapsed. A `RECONCILIATION_REQUIRED` row with 29/30 instead goes to platform remediation. The example sends both severities to the lab recipient; for real paging, route `PAGE` to the on-call incident integration and `WARN` to a ticket or channel. Data platform owns the alert and routes by the evidence table in §6.1.
- **Deduplicate and escalate:** this alert is the send ledger's only writer; don't schedule independent calls to the procedure. After Snowflake accepts a mail request, subsequent evaluations suppress that `(batch, rule, severity)`. `PAGE` can still be emitted after `WARN`. This is not exactly-once delivery: interruption after send but before the insert can produce a duplicate, and an accepted email can later fail delivery. Verify receipt and inspect [`NOTIFICATION_HISTORY`](https://docs.snowflake.com/en/sql-reference/functions/notification_history); don't mark a failed send as delivered. For a durable pager use an idempotency key at the receiver and track acknowledgements/redrive. Correlate changes in symptoms and severity to one incident per environment/dataset/slot.
- **Resolve:** `DELIVERY_NOT_VERIFIED` clears when that slot verifies. A consumer incident stays open until the approved slot is released or an operator explicitly links and verifies a superseding release. Check `RELEASED_AT` and the consumer view; leave on-time SLI misses unchanged. The send ledger is immutable evidence, not an incident manager: this lab sends once per rule/severity, does not send resolution mail, and does not reopen the same rule for a single immutable batch.
- **Watch the watcher:** run the queries below as the alert owner. Look for `CONDITION_FAILED`, `ACTION_FAILED`, or no recent completed evaluations. In production, have an external scheduler check for the latest completed evaluation and calendar coverage; page if evaluation is more than 15 minutes stale for this five-minute schedule or the check keeps failing. Test the notification route end to end with a controlled canary. Failure notifications for Snowflake Tasks via a [cloud queue integration](https://docs.snowflake.com/en/user-guide/tasks-errors) complement this rule; they don't cover successful-but-empty runs, stopped schedules, or missed deliveries.

```sql
SHOW ALERTS LIKE 'ALRT_COPY_ORDERS' IN SCHEMA INGEST_DB.OPERATIONS;

SELECT SCHEDULED_TIME, COMPLETED_TIME, STATE, CONDITION_QUERY_ID, ACTION_QUERY_ID
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.ALERT_HISTORY(
  SCHEDULED_TIME_RANGE_START => DATEADD('hour', -1, CURRENT_TIMESTAMP()),
  SCHEDULED_TIME_RANGE_END => CURRENT_TIMESTAMP(),
  ALERT_NAME => 'ALRT_COPY_ORDERS'
))
WHERE DATABASE_NAME = 'INGEST_DB' AND SCHEMA_NAME = 'OPERATIONS'
ORDER BY SCHEDULED_TIME DESC;
```

### 6.4 Runbook: correlate the slot, attempt, statement, and files

**Start from the alert's `BATCH_ID`.** Do not use the most recent task query or newest object as a proxy for this batch. File errors and SQL text may contain source values: run these diagnostics from a restricted role and send only status, approved IDs and counters to the pager.

```sql
SET BATCH_TO_INSPECT = 'batch-001';

SELECT *
FROM INGEST_DB.OPERATIONS.V_COPY_ORDERS_MONITOR
WHERE BATCH_ID = $BATCH_TO_INSPECT;

SELECT ATTEMPT_NUMBER, ATTEMPT_STATUS, STARTED_AT, FINISHED_AT,
       QUERY_ID, ROWS_PARSED, ROWS_LOADED, ERROR_COUNT, ERROR_MESSAGE
FROM INGEST_DB.OPERATIONS.INGEST_ATTEMPT
WHERE DATASET = 'ORDERS' AND BATCH_ID = $BATCH_TO_INSPECT
ORDER BY ATTEMPT_NUMBER DESC;

SELECT STAGE_RELATIVE_PATH, EXPECTED_ROW_COUNT, FILE_STATUS, COPY_STATUS,
       ROWS_PARSED, LOADED_ROW_COUNT, ERROR_COUNT, LAST_QUERY_ID, ERROR_MESSAGE
FROM INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE
WHERE DATASET = 'ORDERS' AND BATCH_ID = $BATCH_TO_INSPECT
ORDER BY STAGE_RELATIVE_PATH;

SHOW TASKS LIKE 'TSK_COPY_VERIFIED_BATCHES' IN SCHEMA INGEST_DB.OPERATIONS;

SELECT NAME, STATE, SCHEDULED_TIME, QUERY_START_TIME, COMPLETED_TIME,
       QUERY_ID, ERROR_CODE, ERROR_MESSAGE
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.TASK_HISTORY(
  SCHEDULED_TIME_RANGE_START => DATEADD('hour', -2, CURRENT_TIMESTAMP()),
  SCHEDULED_TIME_RANGE_END => CURRENT_TIMESTAMP(),
  DATABASE_NAME => 'INGEST_DB',
  SCHEMA_NAME => 'OPERATIONS',
  TASK_NAME => 'TSK_COPY_VERIFIED_BATCHES',
  RESULT_LIMIT => 200
))
ORDER BY SCHEDULED_TIME DESC;
```

**Statement versus file history:** the task's query ID identifies the outer `CALL`, not the inner `COPY`. Start with the attempt's `QUERY_ID`. If it is unavailable after a timeout, look up the task's query ID in Query History to find the `CALL` session and time. Then use `QUERY_HISTORY_BY_SESSION(SESSION_ID => <session_id>, ...)` to inspect statements for the expected target and exact file set. The `INGEST/VERIFIED_COPY` tag is shared across runs, so it only narrows the search. Use the same Task history query with `TSK_PUBLISH_COPY_ORDERS` when the loader reconciled but publication stalled.

```sql
-- Exact COPY statement IDs already captured for this batch.
SELECT QUERY_ID, SESSION_ID, QUERY_TAG, EXECUTION_STATUS, START_TIME, END_TIME,
       ERROR_CODE, ERROR_MESSAGE, QUEUED_OVERLOAD_TIME
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.QUERY_HISTORY_BY_WAREHOUSE(
  WAREHOUSE_NAME => 'INGEST_WH',
  END_TIME_RANGE_START => DATEADD('hour', -2, CURRENT_TIMESTAMP()),
  RESULT_LIMIT => 1000
))
WHERE QUERY_ID IN (
  SELECT QUERY_ID FROM INGEST_DB.OPERATIONS.INGEST_ATTEMPT
  WHERE DATASET = 'ORDERS' AND BATCH_ID = $BATCH_TO_INSPECT
);

-- COPY_HISTORY has no QUERY_ID: correlate by target, stage, exact key and time.
SELECT H.FILE_NAME, H.STAGE_LOCATION, H.STATUS, H.ROW_COUNT, H.ROW_PARSED,
       H.ERROR_COUNT, H.FIRST_ERROR_MESSAGE, H.LAST_LOAD_TIME
FROM TABLE(INGEST_DB.INFORMATION_SCHEMA.COPY_HISTORY(
  TABLE_NAME => 'INGEST_DB.RAW.RAW_ORDERS',
  START_TIME => DATEADD('hour', -24, CURRENT_TIMESTAMP())
)) H
WHERE H.PIPE_NAME IS NULL
  AND EXISTS (
    SELECT 1 FROM INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE F
    WHERE F.DATASET = 'ORDERS' AND F.BATCH_ID = $BATCH_TO_INSPECT
      AND (H.FILE_NAME = F.STAGE_RELATIVE_PATH
           OR ENDSWITH(H.FILE_NAME, '/' || F.STAGE_RELATIVE_PATH))
  )
ORDER BY H.LAST_LOAD_TIME DESC;

-- Actual rows already present in the strict orders target, by source object.
SELECT SOURCE_FILE, COUNT(*) AS RAW_ROWS, COUNT(DISTINCT SOURCE_ROW) AS SOURCE_ROWS
FROM INGEST_DB.RAW.RAW_ORDERS
WHERE BATCH_ID = $BATCH_TO_INSPECT
GROUP BY SOURCE_FILE;
```

Validate how your stage paths appear in `FILE_NAME`, `STAGE_LOCATION`, and `SOURCE_FILE`; check the approved stage and narrow the history window to the attempted load before crediting a file. An empty `QUERY_HISTORY` result can mean a narrow window, a result-limit cutoff, or insufficient privileges. For child queries of an owner-rights procedure, task privileges alone may not suffice; grant the incident-read role `MONITOR` on the load warehouse as needed. Information Schema history is short-lived (7 days for past queries/task runs, 14 days for file loads). [Account Usage `QUERY_HISTORY`](https://docs.snowflake.com/en/sql-reference/account-usage/query_history) and [`COPY_HISTORY`](https://docs.snowflake.com/en/sql-reference/account-usage/copy_history) support up to a year, but lag; the file view can lag up to two hours under normal conditions and longer for low-activity tables. Neither substitutes for the immutable manifest and durable attempt ledger. An aborted `COPY` may have no file history; target truncation/recreation also affects evidence.

| What the operator sees | First check and action |
| --- | --- |
| `DELIVERY_NOT_VERIFIED`, no batch row | Check the independent schedule, producer/job status, exact manifest key and verifier log. Missing object, bad checksum and missing permissions are different fixes. No `COPY` retry can repair a delivery that never verified. A late valid delivery joins the same slot and proceeds normally. |
| `QUEUE_STALLED` or `CLAIM_STALE` | Inspect current task state, last completed runs, claim and attempt age, then warehouse queueing and running queries. Suspend intake for the affected work if recovery needs exclusive control. Return a stale claim to `READY` only when you can establish that no load was submitted; otherwise reconcile it. |
| Failed `COPY` with `ABORT_STATEMENT` | Find the inner query and error; check stage access, file bytes and parser/target contract. No rows from that failed statement should be committed, but earlier independent statements might have landed. Fix access or reproduce errors in a disposable target; preserve original objects, correct bad payloads with new immutable keys, and still reconcile prior attempts. |
| `RECONCILIATION_REQUIRED`, e.g. 29/30 on a separately approved `CONTINUE` route | Keep raw isolated from consumers. Inspect per-file `COPY` output and the target's `ERROR_TABLE` for the query. Capture the rejected row under restricted access. Repair and merge only the missing record by stable identity, or rebuild the batch in an isolated target and reconcile before publishing. Do not reload the same file with `FORCE`. |
| Timeout, unknown query, not-returned file or duplicate attempt | Keep the batch unreleased. Find the in-flight or completed statement, then check exact file/row evidence and current target state. If all expected counts are confirmed once, repair the ledger without reloading. If only some are confirmed, retry only demonstrably unresolved keys through an authorized recovery path; the sample dispatcher does not automatically subset an already-verified batch. If the outcome remains ambiguous, replay into isolation and merge after verification, not into the live target. |
| `QUALITY_FAILED` after 30/30, or `RELEASE_OVERDUE` | A parseable row can violate a business rule, and a healthy load can outpace a stalled publisher. Check the publication record, raw batch IDs/order IDs and publisher Task history. Do not change a failed check to `PASSED` to close an incident. |

Periodically audit duplicate batch keys and duplicate `(DATASET, BATCH_ID, STAGE_RELATIVE_PATH)` registrations with `GROUP BY ... HAVING COUNT(*) > 1`; compare registered expectations with the source calendar. Track oldest unresolved age and rejected/parsed and row/byte baselines per dataset, but use baseline deviations for investigation, not as substitutes for exact manifest reconciliation.

### 6.5 Failure drills: verify what the operator will actually see

Use an isolated account/schema and a test mailbox. Start with the two expectation rows from §6.2. For the S3 route, generate the three fixtures below in a disposable local directory. Upload them to `s3://<lab-bucket>/raw/orders/batch-001/` using the provider commands in the [reject lab below](#67-hands-on-load-valid-rows-and-retain-rejected-rows). Register verified keys, bytes and counts only after verification; the §4.3 placeholders are not file measurements. For the Azure route in §5.2, use the [Azure fixture and verifier](03_hands_on_azure_blob_delivery.md) with its own `orders-0042` batch ID, exact paths, expected counts and matching expectation slot.

```bash
set -euo pipefail
for part in 0 1 2; do
  for row in 0 1 2 3 4 5 6 7 8 9; do
    printf '{"order_id":"ORD-%02d","amount":19.50}\n' "$((part * 10 + row + 1))"
  done | gzip -c > "part-$part.jsonl.gz"
done
```

To exercise the exact 29/30 alert without modifying the strict dispatcher, seed **synthetic telemetry only**, once, in the disposable schema. This represents a separate `CONTINUE` load. It does not insert raw rows or prove that Snowflake loaded any file.

```sql
BEGIN TRANSACTION;

INSERT INTO INGEST_DB.OPERATIONS.INGEST_DELIVERY_EXPECTATION
  (DATASET, BATCH_ID, VERIFY_DUE_AT, RELEASE_DUE_AT)
SELECT 'ORDERS', 'lab-partial', CURRENT_TIMESTAMP(), DATEADD('minute', 10, CURRENT_TIMESTAMP());

INSERT INTO INGEST_DB.OPERATIONS.INGEST_BATCH
  (DATASET, BATCH_ID, CONTRACT_VERSION, DELIVERY_STATUS, LOAD_STATUS,
   EXPECTED_FILE_COUNT, EXPECTED_ROW_COUNT, VERIFIED_AT)
VALUES ('ORDERS', 'lab-partial', 1, 'VERIFIED', 'RECONCILE_REQUIRED', 3, 30, CURRENT_TIMESTAMP());

INSERT INTO INGEST_DB.OPERATIONS.INGEST_EXPECTED_FILE
  (DATASET, BATCH_ID, STAGE_RELATIVE_PATH, EXPECTED_BYTES, EXPECTED_ROW_COUNT, SHA256,
   FILE_STATUS, ROWS_PARSED, LOADED_ROW_COUNT, ERROR_COUNT, COPY_STATUS)
SELECT 'ORDERS', 'lab-partial', 'orders/lab-partial/' || F.FILE_NAME, 1, 10, 'lab-only',
       IFF(F.REJECTED = 0, 'LOADED', 'RECONCILE_REQUIRED'), 10, 10 - F.REJECTED,
       F.REJECTED, IFF(F.REJECTED = 0, 'LOADED', 'PARTIALLY_LOADED')
FROM VALUES ('part-0.jsonl.gz', 0), ('part-1.jsonl.gz', 1), ('part-2.jsonl.gz', 0)
  AS F(FILE_NAME, REJECTED);

COMMIT;
```

| Drill | Pass condition |
| --- | --- |
| `batch-missing`: producer silent, all loader calls green | No queue row; monitor reports `DELIVERY_NOT_VERIFIED`, `CONSUMER_OVERDUE = TRUE`, and no file totals. One `PAGE` notice accepted, not one per evaluation. |
| `lab-partial`: 29/30 before consumer deadline | `RECONCILIATION_REQUIRED`, `CONFIRMED_FILES = 2`, `ROWS_LOADED = 29`, `REJECTED_ROWS = 1`, no release. One `WARN` before the deadline; after the deadline, one `PAGE` for the same rule. |
| `batch-001`: clean files and 30 distinct IDs | Three confirmed files, `ROWS_LOADED = 30`, zero errors. Publisher writes one `PASSED` release and the consumer view returns exactly 30 rows. Re-running the publisher does not create another release. |
| Loader suspended and another verified batch waits | After five minutes `QUEUE_STALLED`, even without a task exception. Resume the loader and confirm recovery rather than re-registering the batch. |
| Ledger interrupted after `COPY`, or repeat attempt skips a previously loaded key | File totals stay unknown when per-file evidence is missing. Confirm raw provenance/history before any retry; the release must stay closed until reconciliation completes. |
| Distinct valid JSON files with duplicate order IDs | Raw file counts can reconcile; publication records `FAILED` and consumers see no rows for the batch. |
| An expected delivery arrives late | Verify the original slot, then load and publish normally. The live missing signal clears, but the original verification miss still affects the SLI. |

Use `EXECUTE ALERT INGEST_DB.OPERATIONS.ALRT_COPY_ORDERS;` to trigger an evaluation and wait for completion in `ALERT_HISTORY`. Check both the test mailbox and `COPY_ORDERS_NOTICE`; then run again before the cutoff to verify deduplication. Use the actual error-table lab below to test rejected-row capture, not the synthetic telemetry. Use `ALTER ALERT ... SUSPEND` and `ALTER TASK ... SUSPEND` on the lab alert and both lab tasks when finished so they stop consuming compute and sending notifications.

### 6.6 Choose `ON_ERROR` for the intended acceptance unit

| Policy | What reaches the target when a record is bad? | Error evidence | Choose it when |
| --- | --- | --- | --- |
| `ABORT_STATEMENT` (default for `COPY INTO`) | The failing statement commits no new rows. Earlier independent `COPY` statements are not rolled back. | No row-level error-table records. Start with `QUERY_HISTORY`; aborted loads can be absent from `COPY_HISTORY`. Preflight with `VALIDATION_MODE` where supported. | Fail-fast is more important than partial progress. This remains the dispatcher default in §5. |
| `SKIP_FILE` | The offending file is skipped as a unit; valid files in the same operation can still be processed. | With error logging, one file-level error, not every rejected row. | A file is the minimum all-or-nothing acceptance unit. |
| `CONTINUE` | Valid records load; rejected records are omitted from the target. A file may therefore be partially loaded. | With table error logging enabled, records each rejected row for supported CSV, JSON, and Parquet loads. | The contract explicitly permits salvage of valid rows and requires a repair/quarantine workflow for rejects. |
| `SKIP_FILE_<n>` / percentage threshold | File behavior depends on the threshold; a bad file may be skipped or partly accepted. | Error-table capture is not supported for threshold policies; entries can be absent or incomplete. | Only when the error budget is an approved contract; not when every rejected row must be auditable. |

For a batch of three 10-row files where one row in file 2 is invalid:

- `CONTINUE` can load **29 of 30** rows and record the one rejected row. File 2 is partial; the strict reconciliation rule would leave the batch `RECONCILE_REQUIRED`. The §5 dispatcher does not use this mode.
- `SKIP_FILE` can load the other **20** rows and skip file 2. It provides file-level evidence, but not a diagnostic record for every bad row.
- `ABORT_STATEMENT` fails the `COPY` statement: **0 new rows** from that statement in an otherwise empty test target. **30** is the all-valid baseline, not the abort outcome. Reconcile any earlier independently committed work separately.

**Recommendation:** keep the exact-file production dispatcher on `ABORT_STATEMENT` when a complete verified batch is the acceptance unit. Use `CONTINUE` only on an explicitly approved route where partial raw rows are acceptable and downstream publication stays blocked until rejects are repaired, intentionally waived, or accounted for under a changed contract. Do not silently change the shared dispatcher to `CONTINUE`: its success invariant requires every expected file to be fully `LOADED` with zero errors.

### 6.7 Hands-on: load valid rows and retain rejected rows

This isolated example uses a typed target so conversion and `CHECK`-constraint failures are visible. Create error logging **before** loading; for an existing table use `ALTER TABLE ... SET ERROR_LOGGING = TRUE`. Do not replace a table that a pipe already owns or loads.

Create a disposable gzip NDJSON object with one valid row, one negative amount, and one invalid number. Run only the upload command for your provider. For the SQL, use a lab remediation role with schema `CREATE TABLE`, stage and format access, and a warehouse; the publisher and alert roles do not have these rights. The example assumes S3 stage root `raw/` or Azure stage root `landing/`, so the relative key in both cases is `orders/error-lab-001/orders_bad.jsonl.gz`.

```bash
gzip -c <<'JSON' > orders_bad.jsonl.gz
{"order_id": 7001, "amount": 19.50}
{"order_id": 7002, "amount": -4.00}
{"order_id": 7003, "amount": "not-a-number"}
JSON

# S3: LAB_BUCKET, AWS_REGION, and AWS_PROFILE are set for the disposable lab.
aws s3 cp orders_bad.jsonl.gz \
  "s3://${LAB_BUCKET}/raw/orders/error-lab-001/orders_bad.jsonl.gz" \
  --sse AES256 --region "$AWS_REGION" --profile "$AWS_PROFILE"

# Or Azure: DATA_STORAGE_ACCOUNT and DATA_CONTAINER are set for the lab.
az storage blob upload \
  --account-name "$DATA_STORAGE_ACCOUNT" \
  --container-name "$DATA_CONTAINER" \
  --name "landing/orders/error-lab-001/orders_bad.jsonl.gz" \
  --file orders_bad.jsonl.gz \
  --auth-mode login \
  --overwrite false
```

The first record is valid. The second violates the business check, and the third cannot be converted to the target numeric type. The target deliberately includes constraints so both rejection classes can be observed:

```sql
CREATE TABLE INGEST_DB.RAW.RAW_ORDERS_ERROR_LAB (
  ORDER_ID NUMBER NOT NULL,
  AMOUNT NUMBER(12,2) NOT NULL,
  CONSTRAINT CK_ORDERS_ERROR_LAB_AMOUNT CHECK (AMOUNT >= 0)
)
ERROR_LOGGING = TRUE;

COPY INTO INGEST_DB.RAW.RAW_ORDERS_ERROR_LAB
  FROM @INGEST_DB.RAW.RAW_S3
  FILES = ('orders/error-lab-001/orders_bad.jsonl.gz')
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1')
  MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE
  ON_ERROR = CONTINUE;

-- Capture the COPY statement ID immediately in this same session.
SET COPY_QUERY_ID = LAST_QUERY_ID();

SELECT QUERY_ID,
       TIMESTAMP,
       ERROR_CODE,
       ERROR_METADATA:details:file_name::STRING AS FILE_NAME,
       ERROR_METADATA:details:row_number::NUMBER AS RECORD_NUMBER,
       ERROR_METADATA:error_message::STRING AS ERROR_MESSAGE,
       COALESCE(ERROR_DATA:"$1"::STRING, TO_JSON(ERROR_DATA)) AS SOURCE_RECORD
FROM ERROR_TABLE(INGEST_DB.RAW.RAW_ORDERS_ERROR_LAB)
WHERE QUERY_ID = $COPY_QUERY_ID
  AND ERROR_METADATA:service::STRING = 'copy'
ORDER BY RECORD_NUMBER;

SELECT ORDER_ID, AMOUNT FROM INGEST_DB.RAW.RAW_ORDERS_ERROR_LAB;
```

For Azure, replace `RAW_S3` with the approved `RAW_AZURE` group stage. If your Azure stage root includes an additional path such as `lab/<run>/landing/`, adjust the uploaded blob name and stage-relative `FILES` key to match that stage URL exactly.

The expected result is **1 loaded row and 2 rejected rows**. `ON_ERROR = CONTINUE` allows the valid record to load; `ERROR_LOGGING = TRUE` retains the rejected records and reasons. Expect `COPY`/`COPY_HISTORY` to report the file as `Partially loaded` (or `Load failed` if no row loaded), with loaded and rejected counts. The error table may omit a location field when Snowflake cannot determine it. `ERROR_TABLE` records only errors from loads that happen **after** logging is enabled, and a transaction rollback also rolls back its error records.

The role querying `ERROR_TABLE(target)` needs ownership of the target or both `SELECT` and `SELECT ERROR TABLE` privileges. Error logging also affects supported DML operations on the table; test that behavior before enabling it on a shared production target. Check that `OPT_OUT_ERROR_LOGGING` is not enabled for the COPY session/account when expected errors are missing.

For durable quarantine, snapshot the evidence before clearing or replacing the target/error table. This table contains sensitive source payloads; restrict it to the remediation role:

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.COPY_REJECT_SNAPSHOT (
  DATASET          VARCHAR NOT NULL,
  BATCH_ID         VARCHAR NOT NULL,
  COPY_QUERY_ID    VARCHAR NOT NULL,
  ERROR_TIMESTAMP  TIMESTAMP_LTZ,
  FILE_NAME        VARCHAR,
  RECORD_NUMBER    NUMBER,
  ERROR_CODE       NUMBER,
  ERROR_MESSAGE    VARCHAR,
  SOURCE_RECORD    VARIANT,
  SNAPSHOTTED_AT   TIMESTAMP_LTZ DEFAULT CURRENT_TIMESTAMP()
);

INSERT INTO INGEST_DB.OPERATIONS.COPY_REJECT_SNAPSHOT
  (DATASET, BATCH_ID, COPY_QUERY_ID, ERROR_TIMESTAMP, FILE_NAME,
   RECORD_NUMBER, ERROR_CODE, ERROR_MESSAGE, SOURCE_RECORD)
SELECT 'ORDERS',
       'error-lab-001',
       QUERY_ID,
       TIMESTAMP,
       ERROR_METADATA:details:file_name::STRING,
       ERROR_METADATA:details:row_number::NUMBER,
       ERROR_CODE,
       ERROR_METADATA:error_message::STRING,
       ERROR_DATA
FROM ERROR_TABLE(INGEST_DB.RAW.RAW_ORDERS_ERROR_LAB)
WHERE QUERY_ID = $COPY_QUERY_ID
  AND ERROR_METADATA:service::STRING = 'copy';
```

Run this snapshot once per COPY query ID or add a deduplication key to the remediation workflow before retrying the insert.

#### Production handling of rejected records

1. Persist the `COPY` query ID, batch ID, expected file key, parsed/loaded/error counts, and per-file status before deciding whether the batch can advance.
2. Query `ERROR_TABLE(target)` by `QUERY_ID` for batch `COPY`, or by `ERROR_METADATA:details:pipe_name` for Snowpipe. `COPY_HISTORY` exposes file status and first error; the error table is the row-level evidence.
3. Copy the needed evidence into a restricted, durable reject/quarantine table before clearing errors, replacing the target, or allowing its retention lifecycle to remove the evidence. Keep source file, row number, error code/message, query ID, and source record. Limit access: rejected records and even error messages can contain sensitive values, including columns masked in the target.
4. Correct the source record or create a corrected immutable object under a new replay/correction ID. Validate the repaired records, then load only that correction set through an idempotent repair path keyed by the business key plus source/batch identity.
5. Reconcile accepted rows plus repaired/explicitly waived rejects against the delivery contract. Keep the original batch unreleased until this policy is satisfied; do not report the original 30-row delivery as fully loaded merely because 29 rows landed.

Do **not** routinely `FORCE` the original file after `CONTINUE`: its valid rows may already be in the target and would be duplicated. If atomic-file acceptance is required, use `SKIP_FILE`, correct the file, and load a corrected immutable key instead. The target's error table is a diagnostic source, not a substitute for a durable delivery/reject ledger.

`VALIDATION_MODE = RETURN_ALL_ERRORS` can be useful for a preflight that must not load any rows, but it is not row-level operational logging: it does not evaluate `CHECK` constraints and does not support `COPY` transformations. Use the target error table when the goal is to load valid records while retaining rejected rows; use validation mode only within its documented statement restrictions.

### 6.8 What production teams do and which design to choose

| Public source | Observed practice | What to adopt here |
| --- | --- | --- |
| **GitLab Data Platform (Snowflake/Snowpipe).** [Operator handbook: failure routing](https://handbook.gitlab.com/handbook/enterprise-data/platform/snowflake/snowpipe/), [data freshness](https://handbook.gitlab.com/handbook/enterprise-data/platform/snowflake/#data-freshness), [triage ownership](https://handbook.gitlab.com/handbook/enterprise-data/how-we-work/triage/data-platform-triage/) | Snowflake task and Snowpipe errors go through SNS and Lambda to Slack. Separately, Monte Carlo freshness and volume incidents enter a Data Platform triage workflow; source owners help when the issue is upstream. | Use both execution failure routing and a data-arrival signal. Put a runbook and ownership on the alert. GitLab's public sources do not establish its exact file reconciliation or Snowpipe replay procedure. |
| **Wikimedia Data Platform (adjacent Airflow/Hadoop pipeline, not Snowflake).** [Ingestion lifecycle](https://wikitech.wikimedia.org/wiki/Data_Platform/Systems/Hadoop_Event_Ingestion_Lifecycle), [loss triage](https://wikitech.wikimedia.org/wiki/Data_Platform/Systems/Dealing_with_webrequest_data_loss), [Refine recovery](https://wikitech.wikimedia.org/wiki/Data_Platform/Systems/Refine) | Synthetic canaries distinguish idle from broken streams; operators compare sequence-derived expectations with counts and check adjacent hours for late arrivals before declaring loss. Recovery can target failed tasks and an affected time window. | Get independent evidence, distinguish late from missing, and replay the smallest confirmed gap. Use the verified manifest for this guide; do not adopt Wikimedia's source-specific sequence formula as a generic Kafka count. |
| **Mozilla (documented BigQuery ETL practice, not Snowflake).** [Monitoring integration](https://github.com/mozilla/data-docs/blob/main/src/cookbooks/data_monitoring/bigquery_etl_integration.md) | Teams define freshness and volume monitors next to ETL code. After ETL, Airflow can warn on one rule or block downstream on another; custom rules can carry an owner. | Version thresholds and decide in advance which checks block publication. A post-run check alone cannot detect an ETL run that never started. |

These are documented operating patterns, not evidence that these teams use this guide's exact `COPY` ledger or thresholds.

| Design | Good choice when | What it misses or costs |
| --- | --- | --- |
| **Snowflake Task + durable ledger + scheduled Alert** | A small number of routes already share Snowflake control state; want exact batch/file evidence with minimal new infrastructure. | Separate monitoring compute has a cost. A Snowflake outage or stopped schedule needs an external watchdog. Email is fine for a lab, not a complete incident lifecycle. |
| **External orchestrator + central incident routing** | Upstream Kafka/object storage/orchestrator already owns delivery windows, or the on-call must detect Snowflake and alerting outages independently. Pass batch IDs and statement IDs into the central incident system and persist/reconcile them in the ledger. | Adds cross-system state, credentials and retry semantics. A successful DAG is no stronger than a successful Task unless it checks expected files, counts and release. Keep a single dispatcher authority per route. |
| **dbt/quality or observability layer on released data** | Need business checks, anomaly trends, lineage and consumer impact. Place blocking checks before the release boundary where possible. | Does not replace an independent expectation, manifest reconciliation or row-level reject evidence. A table can look fresh after another batch lands. |

**Good:** independently expect the 10:00 slot, hold publication until exact files and rows reconcile, and page with an actionable batch ID if the release deadline passes. **Bad:** page only on `TASK_HISTORY.STATE = 'FAILED'`, add `CONTINUE` to keep the graph green, and retry the whole prefix with `FORCE`. That combination can miss silence, quietly accept partial data and duplicate the accepted rows during recovery.

## 7. Cookbook and architecture alternatives

### Recipe A: one verified orders batch

1. Verifier writes `ORDERS/batch_id/VERIFIED` and exact file rows.
2. Verify expected-file count and row totals against manifest.
3. Task claims the batch and issues `COPY INTO RAW_ORDERS ... FILES=(...)`.
4. Compare per-file `COPY` output with expected file keys, counts and errors.
5. Mark `LOAD_RECONCILED` only after every file has a confirmed load outcome.
6. Run raw-level and business-level checks before publishing downstream.

### Recipe B: group stage, separate raw tables

Use `RAW_S3` or an approved Azure group stage as the location, but create a separate route/format/target for `ORDERS` and `CUSTOMERS`. Verify and copy the two datasets independently. If the product requires atomic publication of both, define a **group manifest** and a parent batch state: only release the group when both dataset batches reconcile. Separate `COPY` statements are not a cross-table atomic transaction.

### Recipe C: automatic inventory for legacy objects

If files already exist and there is no manifest, use a directory table or narrow `LIST` to discover candidate objects, then reconcile them against source-side counts/offsets and insert a controlled backfill manifest. Do **not** mark the result `VERIFIED` merely because Snowflake can list the prefix. The verifier must have an independent completeness contract.

### Recipe D: load Confluent Kafka records with metadata

**Goal:** load each Kafka record into exactly three columns: `INGESTED_AT TIMESTAMP_LTZ`, `DATA VARIANT`, and `METADATA VARIANT`. Keep the producer's JSON metadata nested inside `METADATA`, alongside the Kafka record timestamp, topic, offset, and partition.

```text
Producer -> Kafka topic orders -> Confluent Cloud Amazon S3 Sink + InsertField
         -> gzip NDJSON under raw/kafka-lab/orders/ -> COPY INTO RAW_ORDERS_EVENTS
```

Use an isolated Kafka environment with a one-partition `orders` topic for this example. In Snowflake, use the [shared S3 stage](04_stage_and_storage_integration.md#8-aws-s3-lab-one-raw-stage-many-datasets) as `INGEST_DB.RAW.RAW_S3`, rooted at `s3://<lab-bucket>/raw/`, and reuse the [named gzip NDJSON format](05_file_formats_and_parsing.md#21-register-versioned-formats) `INGEST_DB.RAW.ORDERS_JSONL_GZ_V1`. The lab prefix `raw/kafka-lab/orders/` is separate from the guide's `raw/orders/` and `raw/customers/` routes. Check that no existing pipe covers the lab files before testing.

#### D.1 Produce a key and JSON value, not Kafka-assigned fields

The producer sends to `orders` with a key such as `ORD-1001`. Its `value` contains only the business `data` object and the application's `metadata` object. Kafka exposes `topic`, `partition`, `offset`, and timestamp separately to the consumer. The producer selects the topic, the client can use the key to choose a partition, and Kafka assigns the offset on append. The Kafka timestamp is normally set by the producer/client (`CreateTime`) or by the broker (`LogAppendTime`), depending on the topic configuration; it is not the application's `event_time`.

With the Confluent CLI already pointed at the disposable cluster, publish these records **after the connector in D.2 is running**:

```bash
confluent kafka topic produce orders --parse-key --delimiter '|' --value-format string <<'ORDERS'
ORD-1001|{"data":{"order_id":"ORD-1001","customer_id":"C-42","amount":125.50,"currency":"USD"},"metadata":{"event_id":"evt-001","event_type":"order_created","event_time":"2026-12-01T10:15:00Z","source":"checkout-service"}}
ORD-1002|{"data":{"order_id":"ORD-1002","customer_id":"C-43","amount":89.00,"currency":"USD"},"metadata":{"event_id":"evt-002","event_type":"order_created","event_time":"2026-12-01T10:15:28Z","source":"mobile-app"}}
ORDERS
```

`--parse-key` splits the line at `|`. The right-hand side is sent as plain JSON text bytes, not a quoted JSON string or a Schema Registry envelope. That is why the sink input format in this lab is `JSON`, not `JSON_SR`.

#### D.2 Enrich the sink's output and write a file to S3

Add these properties to a [Confluent Cloud Amazon S3 Sink connector](https://docs.confluent.io/cloud/current/connectors/cc-s3-sink/cc-s3-sink.html). Use your lab bucket and configure Kafka/S3 authentication separately. `InsertField$Value` adds four top-level fields to the record as the sink processes it; it does not modify the record stored in Kafka.

```json
{
  "name": "orders-kafka-metadata-lab",
  "connector.class": "S3_SINK",
  "tasks.max": "1",
  "topics": "orders",
  "s3.bucket.name": "<lab-bucket>",
  "topics.dir": "raw/kafka-lab",
  "mode": "GENERIC",
  "input.data.format": "JSON",
  "output.data.format": "JSON",
  "format.json.schema.enable": "false",
  "compression.codec": "JSON - gzip",
  "partitioner.class": "DefaultPartitioner",
  "flush.size": "1000",
  "rotate.schedule.interval.ms": "60000",
  "transforms": "addKafkaMetadata",
  "transforms.addKafkaMetadata.type": "org.apache.kafka.connect.transforms.InsertField$Value",
  "transforms.addKafkaMetadata.timestamp.field": "kafka_timestamp_ms",
  "transforms.addKafkaMetadata.topic.field": "kafka_topic",
  "transforms.addKafkaMetadata.offset.field": "kafka_offset",
  "transforms.addKafkaMetadata.partition.field": "kafka_partition"
}
```

`topics.dir` sets the base S3 prefix. The sink adds `orders/` from the Kafka topic and `partition=0/` from `DefaultPartitioner`. `flush.size` is a record-count trigger; two test records alone will not reach 1,000. Scheduled rotation lets the small test file close without waiting for more records. It is **not** an end-to-end latency guarantee and invalidates the connector's exactly-once guarantee. In production, choose file size and rotation together with the freshness target and deduplication policy.

An illustrative object key is `raw/kafka-lab/orders/partition=0/orders+0+0000000123.json.gz`. Its decompressed content has one JSON object per line. The times and offsets below are examples; inspect the actual file to get the assigned values.

```jsonl
{"data":{"order_id":"ORD-1001","customer_id":"C-42","amount":125.50,"currency":"USD"},"metadata":{"event_id":"evt-001","event_type":"order_created","event_time":"2026-12-01T10:15:00Z","source":"checkout-service"},"kafka_timestamp_ms":1796120102000,"kafka_topic":"orders","kafka_offset":123,"kafka_partition":0}
{"data":{"order_id":"ORD-1002","customer_id":"C-43","amount":89.00,"currency":"USD"},"metadata":{"event_id":"evt-002","event_type":"order_created","event_time":"2026-12-01T10:15:28Z","source":"mobile-app"},"kafka_timestamp_ms":1796120130000,"kafka_topic":"orders","kafka_offset":124,"kafka_partition":0}
```

`0000000123` in the filename is the **starting offset of the file**. Row two carries its own actual offset, `124`, because the sink enriched that record. Do not derive per-row offsets from the filename and row number: a file need not contain a contiguous run of offsets. `GENERIC` without the transform would write the original value but would not embed those four Kafka fields; the producer's JSON `metadata` is also distinct from Kafka keys and headers.

#### D.3 Load three columns with `COPY INTO`

Run with a warehouse and a role that can read the stage and file format, and create, insert into, and query the lab target. Use `LIST` to identify the committed object. Replace the sample `FILES` entry with its actual **stage-relative** key: omit the leading S3 prefix `raw/` because the stage URL already includes it. If the records landed in separate files, name both exact keys.

```sql
CREATE TABLE INGEST_DB.RAW.RAW_ORDERS_EVENTS (
    INGESTED_AT TIMESTAMP_LTZ NOT NULL,
    DATA        VARIANT NOT NULL,
    METADATA    VARIANT NOT NULL
);

LIST @INGEST_DB.RAW.RAW_S3/kafka-lab/orders/;

COPY INTO INGEST_DB.RAW.RAW_ORDERS_EVENTS (INGESTED_AT, DATA, METADATA)
FROM (
    SELECT
        METADATA$START_SCAN_TIME,
        $1:data,
        TO_VARIANT(OBJECT_CONSTRUCT(
            'timestamp_ms', $1:kafka_timestamp_ms::NUMBER,
            'topic',        $1:kafka_topic::VARCHAR,
            'offset',       $1:kafka_offset::NUMBER,
            'partition',    $1:kafka_partition::NUMBER,
            'metadata',     $1:metadata
        ))
    FROM @INGEST_DB.RAW.RAW_S3
)
FILES = ('kafka-lab/orders/partition=0/orders+0+0000000123.json.gz')
FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1')
ON_ERROR = ABORT_STATEMENT;
```

`$1` is one parsed JSON record; the `SELECT` maps to the three target columns in order. `INGESTED_AT` is when Snowflake began scanning the file, `METADATA:timestamp_ms` is the Kafka record time in Unix milliseconds, and `METADATA:metadata:event_time` is the producer's business event time. Retain all three: a replay changes the Snowflake scan time, but the original Kafka and business times in the file stay the same.

For the second sample record, `DATA:order_id` is `ORD-1002` and the `METADATA` column contains:

```json
{
  "timestamp_ms": 1796120130000,
  "topic": "orders",
  "offset": 124,
  "partition": 0,
  "metadata": {
    "event_id": "evt-002",
    "event_type": "order_created",
    "event_time": "2026-12-01T10:15:28Z",
    "source": "mobile-app"
  }
}
```

#### D.4 Verify the mapping and choose how to automate

Check the `COPY` result for loaded files, two loaded rows in total, and zero errors. Then inspect the raw target:

```sql
SELECT INGESTED_AT,
       DATA:order_id::VARCHAR AS ORDER_ID,
       METADATA:topic::VARCHAR AS KAFKA_TOPIC,
       METADATA:partition::NUMBER AS KAFKA_PARTITION,
       METADATA:offset::NUMBER AS KAFKA_OFFSET,
       TO_TIMESTAMP_NTZ(METADATA:timestamp_ms::NUMBER, 3) AS KAFKA_TIME_UTC,
       METADATA:metadata:event_id::VARCHAR AS EVENT_ID,
       METADATA:metadata AS PRODUCER_METADATA
FROM INGEST_DB.RAW.RAW_ORDERS_EVENTS
ORDER BY KAFKA_TOPIC, KAFKA_PARTITION, KAFKA_OFFSET;
```

Expect the two order IDs, topic `orders`, partition `0`, distinct per-record offsets, and each original metadata object. A successful `COPY` does not prove that the four Kafka fields are present: `OBJECT_CONSTRUCT` omits SQL `NULL` values, so the resulting object can be non-null but incomplete. Validate the required fields and types in raw quality checks before downstream publication. For replay deduplication, `(topic, partition, offset)` identifies a Kafka record within one source cluster; include source-cluster identity if multiple clusters write the same table.

- **Verified batch:** reuse this projection with exact `FILES` from a verified delivery. Deploy a separate route if you adopt the dispatcher in §5; its existing orders route and target are unchanged. The S3 Sink's file commit alone does not declare a complete batch.
- **Automatic per-file load:** use the projection in `CREATE PIPE ... AUTO_INGEST = TRUE AS COPY ...`, omit `FILES`, narrow the `FROM` to `@INGEST_DB.RAW.RAW_S3/kafka-lab/orders/`, and use `ON_ERROR = SKIP_FILE` with monitoring for failed files. Pipes do not support `FILES` or `ABORT_STATEMENT`. Configure [S3 object-created notifications](07_snowpipe_file_auto_ingest.md#43-connect-s3-event-notifications) for `raw/kafka-lab/orders/`. One stable pipe can cover all Kafka partition folders under that prefix. Test the auto-ingest version with new files or an isolated target; do not load the same files into the same table via both paths.

### Alternative orchestrators

| Tool | Production steps | When it fits |
| --- | --- | --- |
| Snowflake Task + procedure | Verifier writes queue; task polls; procedure claims/copies/reconciles; task history and notification integration alert | All control state and transformations are in Snowflake; simple cadence is acceptable |
| Airflow / Dagster | Sensor/event starts DAG; verify ledger; branch by dataset; submit `COPY`; persist query ID; wait/reconcile; retry only unresolved files | Existing platform already owns cross-system dependencies/SLA |
| Azure Data Factory / Functions | Event Grid or schedule invokes verifier/orchestrator; managed identity accesses Azure; Snowflake connector executes load; write status to durable ledger | Azure-native governance and operations |
| AWS Step Functions / Lambda | S3 event/manifest event starts state machine; verifier; Snowflake task/connector; reconcile; retry with idempotency key | AWS-native event orchestration |
| Snowpipe | Per-file notifications load automatically; downstream gate waits for batch-level reconciliation | Low latency is more important than waiting for full batch before raw landing |

Do not run multiple independent schedulers against the same queue without a claim/lease protocol. The orchestrator must store Snowflake query IDs and separate *request accepted*, *query completed*, *file loaded*, and *batch reconciled* states.

## 8. Decision records

| Requirement | Choice | Trade-off |
| --- | --- | --- |
| Whole-batch completeness before load | Verifier ledger + Task/procedure + `FILES` list | Extra queue and polling latency; deterministic expected set |
| Minimize latency per independent file | Snowpipe, gate downstream batch release | Partial raw state is visible internally; require publication barrier |
| Heterogeneous datasets on one cloud prefix | One group stage, per-dataset format/target/prefix | Fewer storage objects, wider stage scope; grants must not pretend paths are ACLs |
| Strong dataset isolation | Narrow stages/roles and optionally separate cloud identity | More objects/IAM work; enforce cloud isolation if a shared integration identity can read both |
| Correctable raw ingestion | Keep original files immutable; retry/replay with new run ID and isolated reconciliation | Storage/metadata cost; avoids mutating historical evidence |
| Error policy | `ABORT_STATEMENT` for strict controlled batch; explicit quarantine for malformed rows | Can block a batch; `CONTINUE` risks unnoticed partial acceptance unless monitored |
| Rejected-row evidence | `CONTINUE` + target `ERROR_LOGGING` + restricted reject snapshot | Valid rows land immediately; source records/errors are sensitive and the batch remains unreconciled |
| Whole-file acceptance | `SKIP_FILE` and corrected immutable file/replay | No partial rows from that file, but error evidence is file-level rather than one record per bad row |
| Load observability | Durable batch/file/attempt ledger plus `COPY_HISTORY`, query and Task history | More metadata to retain; avoids relying on finite history and query success alone |
| File deletion | Lifecycle after replay/audit window | Storage cost while retained; `PURGE` removes evidence and expands privileges |

**Architecture insight:** `COPY INTO` gives a file-load mechanism, not an end-to-end batch transaction. The pipeline's unit of correctness is the **manifest plus reconciled load ledger**, especially when a dataset group writes to multiple tables.

## 9. Completion checklist

- [ ] Register verified batches only from a trusted verifier, with immutable exact file keys, checksum and count.
- [ ] Use explicit dataset route, stage, format and target allowlists.
- [ ] Demonstrate automatic task discovery after a new verified batch arrives in the control table.
- [ ] Demonstrate `orders` and `customers` on AWS/S3 and Azure/Blob stage paths.
- [ ] Demonstrate 20/30, one failed file, duplicate retry and ambiguous timeout outcomes; hold downstream in each incomplete case.
- [ ] On a disposable target, compare an all-valid 30-row baseline with a one-bad-row batch: `ABORT_STATEMENT` commits 0 new rows, `SKIP_FILE` can commit 20, and `CONTINUE` can commit 29. Check statement history for the abort and per-file outcomes for the other modes.
- [ ] Enable error logging before the test load, query and snapshot rejected-row details by `QUERY_ID`, and verify access is restricted because the error table contains source data.
- [ ] Persist query IDs and per-file statuses; alert on queue age, task failure and reconciliation gaps.
- [ ] Register independent delivery expectations; verify that an empty healthy queue still alerts on a missed slot. Drill aged work, partial/rejected loads, business-quality failure, late release, notification deduplication and a stopped monitor.
- [ ] Keep provider objects through the replay period; document authorized lifecycle cleanup.

**Verification boundary:** the example SQL is not run in a live Snowflake account. Test procedure compilation, exact result-column names/types, privileges, file layout and task behavior in an isolated account before production.

## References

- Snowflake: [`COPY INTO table`](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table), [`COPY_HISTORY`](https://docs.snowflake.com/en/sql-reference/functions/copy_history), [load error tables](https://docs.snowflake.com/en/user-guide/data-load-error-tables), [query load errors](https://docs.snowflake.com/en/user-guide/data-load-error-tables-query), [troubleshooting bulk loads](https://docs.snowflake.com/en/user-guide/data-load-bulk-ts), [tasks](https://docs.snowflake.com/en/user-guide/tasks-intro), [task history](https://docs.snowflake.com/en/sql-reference/functions/task_history), [query history](https://docs.snowflake.com/en/sql-reference/functions/query_history), [alerts](https://docs.snowflake.com/en/user-guide/alerts), [email integrations](https://docs.snowflake.com/en/sql-reference/sql/create-notification-integration-email).
- Recipe D: [Confluent CLI producer](https://docs.confluent.io/confluent-cli/current/command-reference/kafka/topic/confluent_kafka_topic_produce.html), [Confluent Cloud Amazon S3 Sink](https://docs.confluent.io/cloud/current/connectors/cc-s3-sink/cc-s3-sink.html), [`InsertField` SMT](https://docs.confluent.io/cloud/current/connectors/transforms/insertfield.html), [Snowflake staged file metadata](https://docs.snowflake.com/en/user-guide/querying-metadata), [supported `COPY` transformations](https://docs.snowflake.com/en/user-guide/data-load-transform).
- Related guides: [delivery and verifier](01_files_in_object_storage.md), [Stage / AWS / Azure / group-stage lab](04_stage_and_storage_integration.md), [format contracts](05_file_formats_and_parsing.md), [Snowpipe](07_snowpipe_file_auto_ingest.md).
