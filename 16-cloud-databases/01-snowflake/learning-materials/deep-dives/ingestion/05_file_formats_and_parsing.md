# Snowflake File Formats: contracts, parsing, and production rollout

**Audience:** data engineers through platform architects. **Prerequisites:** [Stage and storage integration](04_stage_and_storage_integration.md), and a private S3 or Azure landing path. The examples use the shared `orders` + `customers` raw-stage layout from that guide. **Outcome:** define, test, version, deploy, monitor, and safely change parsing rules without confusing a successfully parsed file with a valid delivery or correct business data.

This guide owns the **parser contract**. A file format describes bytes to Snowflake; it does not discover files, verify a manifest, load a target table, or enforce business truth. Those responsibilities belong to the [object-storage verifier](01_files_in_object_storage.md), [`COPY INTO`](06_copy_into_batch_loading.md), or [Snowpipe](07_snowpipe_file_auto_ingest.md).

## 1. A file format is a parser contract, not a schema registry

```mermaid
flowchart LR
    O[Finalized object] --> S[Stage selects a location]
    S --> F[File format parses bytes]
    F --> C[Copy / Snowpipe maps parsed records]
    C --> R[(Raw table)]
    R --> Q[Schema and business checks]
```

| Question | Owner | Example |
| --- | --- | --- |
| Which object keys are in scope? | Stage plus caller path / exact file selection | `@RAW_S3/orders/batch-001/` |
| Is this complete and replayable? | Producer, manifest, independent verifier | Expected object keys, checksum and source offsets |
| How do bytes become records/columns? | Named file format or inline `FILE_FORMAT` | Gzip JSON Lines, one document per line |
| Which records enter a table? | `COPY INTO`, target schema/constraints, or pipe | `ON_ERROR`, mapping and target columns |
| Are these the correct orders? | Source reconciliation, raw controls, dbt/business checks | Unique key, amount reconciliation and version policy |

**Trap:** create a single format named `AUTO_DETECT_EVERYTHING` and assume Snowflake will infer CSV vs JSON vs Parquet from each key. Snowflake does not choose an arbitrary named format per object in a mixed-format prefix. The default type is CSV, and CSV can return misleading positional data rather than an obvious parser failure. **Good:** route each dataset to a versioned named format, or explicitly select the format in a bounded query/load. For a shared stage, route `orders/` through JSON and `customers/` through CSV. Additional named objects cost governance and deployment work; guessing at runtime costs correctness and makes failures harder to reproduce.

### 1.1 Format decision table

| Source encoding | Snowflake format | Typical stage query | Production checks |
| --- | --- | --- | --- |
| CSV / delimited text | `TYPE = CSV` | `$1`, `$2`, … or header-aware loading | Header contract, delimiter, quoting, width, nulls, encoding, line endings |
| NDJSON: one complete JSON document per line | `TYPE = JSON`, usually `MULTI_LINE = FALSE` if the producer contract requires one line/object | `$1:order_id::STRING` | JSON syntax, duplicate keys policy, required fields, document count |
| JSON documents spanning lines | `TYPE = JSON MULTI_LINE = TRUE` | Same `VARIANT` expression | Confirm each document is complete and record boundaries are unambiguous |
| Parquet | `TYPE = PARQUET` | `$1:column_name` or column mapping | Producer schema/version, logical types, compatible writer, nullability |
| Avro / ORC / XML | `TYPE = AVRO / ORC / XML` | Semi-structured/format-specific extraction | Supported format capabilities, schema evolution, representative fixtures |

JSON, Avro, ORC and Parquet are semi-structured formats; each top-level complete object is loaded as a record. CSV header names do not automatically become stable relational mappings just because a header exists; configure header parsing/matching intentionally. Formats specify parser behavior, not a target-table schema.

### 1.2 Important options and their consequences

The exact supported options depend on the format type. See the current [`CREATE FILE FORMAT` reference](https://docs.snowflake.com/en/sql-reference/sql/create-file-format); do not paste a CSV-only option into a JSON format.

| Option | What it controls | Use / trap |
| --- | --- | --- |
| `TYPE` | `CSV` default, `JSON`, `AVRO`, `ORC`, `PARQUET`, `XML` | Match the producer contract. A wrong type can fail loudly or misparse silently. |
| `COMPRESSION` | Decompression on load; `AUTO` default | `AUTO` recognizes common algorithms except Brotli, which must be explicit. Use `GZIP`/`NONE` when contract precision matters. File suffix alone is not the setting. |
| CSV `FIELD_DELIMITER`, `RECORD_DELIMITER` | Field and row boundaries | Match the producer exactly. Multi-byte delimiters need correct UTF-8/hex form. Wrong delimiter can shift every column. |
| CSV `FIELD_OPTIONALLY_ENCLOSED_BY`, `ESCAPE`, `ESCAPE_UNENCLOSED_FIELD` | Quoting/escaping | Match the writer's dialect. Test embedded delimiter, embedded quote, escape, newline and trailing empty field. |
| CSV `SKIP_HEADER` | Number of leading records to discard | Use only for stable header rows. A header appearing in every file can be skipped; a headerless file could lose real rows. |
| CSV `PARSE_HEADER` | Makes CSV headers available for header-based mapping | Use with a deliberate header contract. Do not simultaneously assume a positional mapping. |
| CSV `ERROR_ON_COLUMN_COUNT_MISMATCH` | Whether unequal row widths are an error | Strict contract: keep it enabled and test. Disabling can conceal truncated/extra fields. |
| CSV `EMPTY_FIELD_AS_NULL`, `NULL_IF` | Distinguish empty fields and configured null tokens | Understand whether empty string, `NULL`, and missing column mean different business states. `NULL_IF` can transform literal strings too. |
| CSV `MULTI_LINE` | Whether quoted CSV fields may span records | Set `FALSE` only when producer guarantees record delimiters never occur in fields. For large uncompressed CSV, this may enable parallel scanning under documented conditions. |
| CSV `ENCODING`, `SKIP_BYTE_ORDER_MARK` | Character decoding and BOM treatment | Prefer UTF-8 contract. Test BOM explicitly; do not silently replace invalid characters unless data-loss policy permits it. |
| JSON `MULTI_LINE` | Whether a JSON record can span lines | Set to match serialization. `FALSE` rejects a JSON document spanning lines; `TRUE` is not a substitute for NDJSON contract checks. |
| JSON `STRIP_OUTER_ARRAY` | Emits array elements as rows instead of retaining one top-level array | Only when producer emits one array whose elements are intended records. Test empty/singleton arrays. |
| JSON `STRIP_NULL_VALUES` | Removes object properties with JSON null values | Usually leave false for raw fidelity; removal can collapse “explicit null” and “absent” distinctions. |
| JSON `ALLOW_DUPLICATE` | Permits duplicate object keys | Prefer `FALSE` for deterministic contracts; duplicate-key meaning may vary between producers/consumers. |
| JSON `ENABLE_OCTAL` | Accepts octal numeric syntax | Keep false unless upstream contract explicitly permits non-standard numeric literals. |
| JSON `IGNORE_UTF8_ERRORS`, `REPLACE_INVALID_CHARACTERS` | How malformed character sequences are handled | Avoid lossy “success” parsing in raw ingestion; preserve evidence and quarantine/reject. |
| `DATE_FORMAT`, `TIME_FORMAT`, `TIMESTAMP_FORMAT` | Conversion pattern for supported load mappings | Prefer ISO-8601 strings and explicit downstream casts. These settings don't make a timestamp semantically correct. |
| Parquet `USE_LOGICAL_TYPE` | Applies Parquet logical-type interpretation | Validate decimal, timestamp and timezone behavior with producer-generated samples. |
| Parquet `USE_VECTORIZED_SCANNER` | Chooses the vectorized Parquet reader | Benchmark representative files; compatibility and feature constraints depend on data. |
| Parquet `BINARY_AS_TEXT` | Interpret binary values as text in applicable cases | Only if producer contract says those bytes are text; otherwise preserve/decode intentionally. |
| `COMMENT` | Human-readable ownership/contract note | Include owner, contract and change process; never credentials or payload. |
| `TEMPORARY` | Session lifetime | Scratch tests only; not production contract registration. |
| `IF NOT EXISTS` | No-op when same-name object exists | Does not update drift. Inspect the actual object after bootstrap. |
| `OR REPLACE` | Replaces definition | May affect dependent stages/pipes and grants. Avoid unreviewed in-place contract mutation. |
| `CREATE OR ALTER` | Converges supported properties; cannot change `TYPE` | Review `ALTER FILE FORMAT` limitations. Create V2 when parser semantics or type change. |
| `DEFINE` | Declarative DCM project definition | Only inside DCM Projects, not standalone worksheet SQL. |

### 1.3 Reuse formats by serialization contract, not by table

A named file format is a reusable Snowflake object that tells Snowflake how to interpret file bytes. It is **not attached to one table** and does not describe that table's columns or business schema. Create and grant a format according to the producer's stable serialization contract; let each `COPY INTO` or pipe choose its target and mapping.

The reuse boundary is the complete set of parser behaviors that must be the same:

- **Not a reason to create another format:** a different table name, path, cloud provider, JSON field set, target column list, or number of CSV columns.
- **Usually a reason to create another format:** a different file type or compression contract; different CSV delimiter, header, quoting, encoding or null handling; JSON Lines versus an outer JSON array; or a Parquet interpretation option that changes how values are read.
- **A reason to create a new version:** a deliberate parser-contract change. Keep V1 for existing/replay traffic while validating and routing V2, instead of silently replacing a shared format.

#### JSON: one parser can serve many tables

If `orders`, `shipments`, and `events` are all gzip NDJSON with one JSON document per line, one JSON file format can parse all three—even if the objects contain different keys. The target and any projection are chosen separately:

```sql
CREATE FILE FORMAT IF NOT EXISTS INGEST_DB.RAW.JSON_GZIP_NDJSON_V1
  TYPE = JSON
  COMPRESSION = GZIP
  MULTI_LINE = FALSE
  ALLOW_DUPLICATE = FALSE
  STRIP_OUTER_ARRAY = FALSE;

COPY INTO INGEST_DB.RAW.RAW_ORDERS
  FROM @INGEST_DB.RAW.RAW_GROUP/orders/
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.JSON_GZIP_NDJSON_V1');

COPY INTO INGEST_DB.RAW.RAW_SHIPMENTS
  FROM @INGEST_DB.RAW.RAW_GROUP/shipments/
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.JSON_GZIP_NDJSON_V1');
```

For raw `VARIANT` landing, both targets can retain each parsed JSON record. If one feed instead writes a JSON array that must be emitted as separate rows, give that behavior its own contract, for example `JSON_GZIP_ARRAY_V1` with `STRIP_OUTER_ARRAY = TRUE`. Likewise, if one feed is compressed and another is not, use explicit `GZIP`/`NONE` formats when that is the contract; use `AUTO` only when accepting the supported compression variations is intentional. Do not create `ORDERS_JSON...` and `SHIPMENTS_JSON...` just because they load into different tables when the parser options are otherwise identical.

#### CSV: share the dialect, not just the extension

Two files ending in `.csv` do not necessarily have the same format. A comma-delimited, UTF-8 file with a header and quoted fields can share one format across several datasets **only if those parser rules match**:

```sql
CREATE FILE FORMAT IF NOT EXISTS INGEST_DB.RAW.CSV_UTF8_COMMA_HEADER_V1
  TYPE = CSV
  COMPRESSION = NONE
  FIELD_DELIMITER = ','
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  SKIP_HEADER = 1
  ENCODING = 'UTF8'
  ERROR_ON_COLUMN_COUNT_MISMATCH = TRUE;

COPY INTO INGEST_DB.RAW.RAW_CUSTOMERS (CUSTOMER_ID, CUSTOMER_NAME)
  FROM (SELECT $1::VARCHAR, $2::VARCHAR
        FROM @INGEST_DB.RAW.RAW_GROUP/customers/)
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.CSV_UTF8_COMMA_HEADER_V1');

COPY INTO INGEST_DB.RAW.RAW_INVENTORY (SKU, QUANTITY)
  FROM (SELECT $1::VARCHAR, $2::NUMBER
        FROM @INGEST_DB.RAW.RAW_GROUP/inventory/)
  FILE_FORMAT = (FORMAT_NAME = 'INGEST_DB.RAW.CSV_UTF8_COMMA_HEADER_V1');
```

The examples use different target columns but the same dialect; that is a mapping difference, not a format difference. If inventory is pipe-delimited, headerless, or uses a different quote/escape/null convention, create a separate named format. Never use `SKIP_HEADER = 1` for a producer that does not guarantee a header in every file.

#### Parquet and other types: schema differences are not automatically format differences

Parquet stores its own column names and physical/logical types. Two tables can have different Parquet schemas and still use the same `TYPE = PARQUET` file format if Snowflake should interpret the encoded types the same way. Separate or version the format when an option such as logical-type handling or binary-as-text changes that interpretation—not merely because one file has `order_id` and another has `customer_id`. Apply the same principle to Avro, ORC, and XML: reuse the parser object when the type-specific parsing behavior is identical.

#### Shared stage, permissions, and naming

A shared stage can point to a group prefix containing several formats. Specify the appropriate named format on each `COPY INTO` or pipe; a single stage-level default is a poor choice when the prefix is heterogeneous, and Snowflake does not select a parser by guessing from each filename extension. The same named parser can be used with S3 and Azure stages when the bytes and contract are the same. Grant consumer roles `USAGE` on the shared format, and keep access to the stage/target separately controlled.

Prefer names that communicate format and contract version, such as `JSON_GZIP_NDJSON_V1`, `CSV_UTF8_COMMA_HEADER_V1`, and `PARQUET_DEFAULT_V1`. Use dataset names only when they help identify a genuinely dataset-specific contract. Separate objects with identical options are sometimes justified by independent ownership or deployment permissions, but otherwise add duplicated configuration and drift without changing parsing behavior.

## 2. Orders and group formats on Azure and AWS

Assume Stage guide resources already exist:

| Dataset | S3 object path | Azure Blob path | Contract |
| --- | --- | --- | --- |
| Orders | `raw/orders/batch-001/orders.jsonl.gz` | `landing/orders/orders-0042/data/partition=0/offsets=...jsonl.gz` | Gzip NDJSON, one object per line |
| Customers | `raw/customers/batch-001/customers.csv` | `landing/customers/batch-001/customers.csv` | UTF-8 CSV, header, comma delimiter |

The Azure orders path above is from the [Azure hands-on](03_hands_on_azure_blob_delivery.md). To repeat the customers example, publish a CSV object in a **separate** dataset prefix using the producer's Azure identity; do not put it into the orders prefix.

### 2.1 Register versioned formats

Run as a deployment role with `CREATE FILE FORMAT` on the schema. The names encode contract version; the comments identify the owner. Keep these formats provider-neutral: S3 and Azure stages can use the same parser when bytes have the same contract.

```sql
CREATE FILE FORMAT IF NOT EXISTS INGEST_DB.RAW.ORDERS_JSONL_GZ_V1
  TYPE = JSON
  COMPRESSION = GZIP
  MULTI_LINE = FALSE
  ALLOW_DUPLICATE = FALSE
  STRIP_OUTER_ARRAY = FALSE
  STRIP_NULL_VALUES = FALSE
  COMMENT = 'orders contract v1; UTF-8 gzip NDJSON; data-platform owns deployment';

CREATE FILE FORMAT IF NOT EXISTS INGEST_DB.RAW.CUSTOMERS_CSV_V1
  TYPE = CSV
  COMPRESSION = NONE
  FIELD_DELIMITER = ','
  RECORD_DELIMITER = '\n'
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  ESCAPE = 'NONE'
  SKIP_HEADER = 1
  ERROR_ON_COLUMN_COUNT_MISMATCH = TRUE
  EMPTY_FIELD_AS_NULL = FALSE
  SKIP_BLANK_LINES = FALSE
  ENCODING = 'UTF8'
  SKIP_BYTE_ORDER_MARK = TRUE
  COMMENT = 'customers contract v1; UTF-8 CSV with one header row';

DESC FILE FORMAT INGEST_DB.RAW.ORDERS_JSONL_GZ_V1;
DESC FILE FORMAT INGEST_DB.RAW.CUSTOMERS_CSV_V1;
```

`FIELD_OPTIONALLY_ENCLOSED_BY = '"'` allows quoted CSV values; `ESCAPE = 'NONE'` states that the producer does not use a separate backslash escape convention. `EMPTY_FIELD_AS_NULL = FALSE` preserves empty strings in string columns rather than turning every empty field into SQL `NULL`; validate the actual semantics for your mapping. This is a deliberately strict sample contract, not a universal CSV recipe. Validate accepted values and defaults in the current Snowflake reference and with actual producer-generated fixtures before production deployment.

### 2.2 Parse each dataset from a shared stage

For S3, use `@INGEST_DB.RAW.RAW_S3/orders/batch-001/` and `/customers/batch-001/` from the [AWS Stage lab](04_stage_and_storage_integration.md#85-create-one-raw-stage-for-both-data-sets). For Azure, use `@INGEST_DB.RAW.RAW_AZURE/<dataset>/<batch>/` from the Azure Stage setup. In both clouds use the matching named format:

```sql
-- AWS or Azure shared stage: choose the exact stage name for that environment.
SELECT METADATA$FILENAME AS source_file,
       METADATA$FILE_ROW_NUMBER AS source_row,
       f.$1:order_id::STRING AS order_id,
       f.$1:customer_id::STRING AS customer_id,
       f.$1:amount_cents::NUMBER(18,0) AS amount_cents
FROM @INGEST_DB.RAW.RAW_S3/orders/batch-001/
  (FILE_FORMAT => 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1') f
ORDER BY source_file, source_row;

SELECT METADATA$FILENAME AS source_file,
       METADATA$FILE_ROW_NUMBER AS source_row,
       f.$1::STRING AS customer_id,
       f.$2::STRING AS customer_name
FROM @INGEST_DB.RAW.RAW_S3/customers/batch-001/
  (FILE_FORMAT => 'INGEST_DB.RAW.CUSTOMERS_CSV_V1') f
ORDER BY source_file, source_row;
```

For Azure, replace only the stage reference with the dataset stage/prefix, for example:

```sql
FROM @INGEST_DB.RAW.RAW_AZURE/orders/orders-0042/data/
  (FILE_FORMAT => 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1') f
```

Prefer bounded paths rather than scanning the shared root. Fully qualify the stage and named format so current database/schema do not affect interpretation. Metadata row number is file position, not a stable business key.

### 2.3 Good and bad parser outcomes

**Bad:** assign JSON format to the entire group stage, then query customer CSV without overriding it. **Mechanism:** Snowflake applies the JSON parser to the CSV bytes; a query can fail or produce values unlike the expected customer columns. **Good:** per-dataset path + named format. The same logical stage can serve heterogeneous contracts because the query/load specifies the parser, but do not allow arbitrary callers to scan all formats with a single unconstrained query.

**Bad:** set `SKIP_HEADER = 1` because “CSV files have headers,” without checking whether each file has a header. **Mechanism:** Snowflake discards the first record of every file; a headerless partition loses actual data. **Good:** make header presence part of the dataset contract and test every producer's output. If producer versions differ, route them to different contracts or normalize before landing.

**Bad:** set `IGNORE_UTF8_ERRORS = TRUE` to clear a load failure. **Mechanism:** invalid bytes may be ignored and different source values can collapse into the same decoded text. **Good:** preserve original object, quarantine the bad file/record, correct upstream encoding or use an explicit agreed replacement policy. This can delay ingestion, but retains evidence and makes data loss visible.

## 3. Production pattern: versioned contract deployment and canary

### 3.1 Deployment decision

Never use `CREATE OR REPLACE FILE FORMAT` as a casual fix to a live shared contract. A format may be bound to multiple stages, `COPY` statements or pipes. A change can alter the meaning of future files without changing the stage path. Use immutable names such as `ORDERS_JSONL_GZ_V1` and `..._V2`; switch one consumer at a time after representative validation.

The production rollout is:

1. Producer publishes contract-versioned immutable keys or declares the contract version in its manifest.
2. CI validates schema/fixture expectations and applies `CREATE FILE FORMAT ... V2` in a controlled deployment.
3. A verifier marks only the known canary delivery ready; do not infer contract version from extension alone.
4. Run staged queries or a validation-only batch to V2; save file-level results and error evidence.
5. Compare parsed counts, required fields, type conversions, business invariants and source checksum/count reconciliation against V1 or source expectations.
6. Route only the canary dataset/batch to V2. Continue routing existing contracts to V1.
7. Promote by updating a reviewed route registry/consumer definition. Roll back the route, not the bytes; retain V1 and the original object through the replay period.
8. Retire V1 only after all consumers and replay/backfill windows have migrated.

### 3.2 Store a deployable parser registry

This table is **application metadata**, not a built-in Snowflake registry. Store only approved object identifiers, version and ownership; never create SQL from untrusted manifest strings.

```sql
CREATE TABLE IF NOT EXISTS INGEST_DB.OPERATIONS.FILE_FORMAT_REGISTRY (
  DATASET              VARCHAR NOT NULL,
  CONTRACT_VERSION     NUMBER NOT NULL,
  FILE_FORMAT_FQN      VARCHAR NOT NULL,
  EXPECTED_TYPE        VARCHAR NOT NULL,
  EXPECTED_COMPRESSION VARCHAR NOT NULL,
  ACTIVE_FOR_NEW_BATCH BOOLEAN NOT NULL DEFAULT FALSE,
  OWNER_TEAM           VARCHAR NOT NULL,
  DEPLOYED_AT          TIMESTAMP_LTZ NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  COMMENT              VARCHAR,
  CONSTRAINT PK_FILE_FORMAT_REGISTRY PRIMARY KEY (DATASET, CONTRACT_VERSION)
);

INSERT INTO INGEST_DB.OPERATIONS.FILE_FORMAT_REGISTRY
  (DATASET, CONTRACT_VERSION, FILE_FORMAT_FQN, EXPECTED_TYPE,
   EXPECTED_COMPRESSION, ACTIVE_FOR_NEW_BATCH, OWNER_TEAM, COMMENT)
SELECT 'ORDERS', 1, 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1',
       'JSON', 'GZIP', TRUE, 'DATA_PLATFORM', 'Initial orders contract'
WHERE NOT EXISTS (
  SELECT 1 FROM INGEST_DB.OPERATIONS.FILE_FORMAT_REGISTRY
  WHERE DATASET = 'ORDERS' AND CONTRACT_VERSION = 1
);
```

Snowflake standard-table primary/unique constraints are generally informational rather than enforced; guarantee uniqueness in the deployment process and add a duplicate check. When activating V2, update the route in one controlled deployment and preserve the prior route for rollback. A metadata table does not alter a pipe's already compiled `COPY` definition automatically.

### 3.3 Canary evidence and queries

Use an isolated canary table or `VALIDATION_MODE` where supported by the exact `COPY` statement. Validation is not a load and does not test all business rules. The next file's [`COPY INTO` guide](06_copy_into_batch_loading.md) covers staging the results and reconciling exact files.

```sql
-- Parser smoke test before COPY: inspect only the known canary prefix.
SELECT METADATA$FILENAME AS file_name,
       COUNT(*) AS parsed_rows,
       COUNT_IF(f.$1:order_id IS NULL) AS missing_order_id,
       COUNT_IF(TRY_TO_NUMBER(f.$1:amount_cents::STRING) IS NULL) AS invalid_amount
FROM @INGEST_DB.RAW.RAW_S3/orders/canary-2026-01/
  (FILE_FORMAT => 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V2') f
GROUP BY METADATA$FILENAME
ORDER BY file_name;
```

`TRY_TO_NUMBER` exposes conversion failures as `NULL` for the canary query; it does not make invalid values acceptable. Compare files, bytes, counts and checksums with the verifier manifest. A successful select means Snowflake could read and parse the selected files under this format. It does not prove every expected file is present.

### 3.4 Debugging and monitoring the format layer

| Symptom | Distinguish | Response |
| --- | --- | --- |
| `LIST` fails | Stage/IAM/network vs parser | Run `DESC STAGE`, check grants and `SYSTEM$VALIDATE_STORAGE_INTEGRATION`; parser has not been exercised yet. |
| `LIST` works; staged `SELECT` fails | Object read, archive tier, decompression, parser syntax | Query one immutable file with explicit format; compare byte checksum and decompression with the producer/verifier. |
| Query succeeds with odd columns | Wrong format/delimiter/header or permissive options | Inspect raw first rows outside production; compare exact bytes and named format `DESC`. |
| Parsed rows decrease by exactly number of files | Header skip, blank-line handling, filter/path or malformed-record policy | Group by `METADATA$FILENAME`, compare to manifest per-file counts, inspect error output. |
| V1 passes but V2 differs | Contract drift, changed defaults/options or producer version | Keep route on V1; diff `DESC FILE FORMAT`, run fixtures and canary on V2. |
| Parquet types change/null out | Logical type, schema evolution, writer version | Inspect producer schema and Snowflake interpretation; don't infer field contracts from one sample file. |

Store canary executions in an operations table with `run_id`, dataset, contract version, file key, expected/observed count, expected checksum reference, query id, status, error summary, start/end time and operator/deployment version. Store no raw customer payload or secrets in that table. Alert separately on missing canary, parser error, count delta and business-rule failure; a “query succeeded” metric alone is not useful.

Where the table's error logging is enabled, the Snowflake error table can capture rejected rows from `COPY INTO`/Snowpipe for supported CSV, JSON and Parquet loads. This may store the **complete source record, including masked values**. Restrict error-table access and define retention; it is not a substitute for raw immutable files or a schema contract. See [error logging](https://docs.snowflake.com/en/user-guide/data-load-error-tables).

## 4. Cookbook: common format contracts

### A. Orders: JSON Lines gzip

```sql
CREATE FILE FORMAT INGEST_DB.RAW.ORDERS_JSONL_GZ_V1
  TYPE = JSON
  COMPRESSION = GZIP
  MULTI_LINE = FALSE
  ALLOW_DUPLICATE = FALSE
  STRIP_OUTER_ARRAY = FALSE;

SELECT f.$1:order_id::STRING,
       f.$1:customer_id::STRING,
       TRY_TO_NUMBER(f.$1:amount_cents::STRING)
FROM @INGEST_DB.RAW.RAW_AZURE/orders/orders-0042/data/
  (FILE_FORMAT => 'INGEST_DB.RAW.ORDERS_JSONL_GZ_V1') f;
```

Use same format with AWS `RAW_S3/orders/<batch>/`. If producer changes to uncompressed JSON, create a new format version or explicitly document `COMPRESSION = NONE`; do not rename a compressed object to `.json` and assume the bytes changed.

### B. Customers: header CSV

```sql
CREATE FILE FORMAT INGEST_DB.RAW.CUSTOMERS_CSV_V1
  TYPE = CSV COMPRESSION = NONE
  FIELD_DELIMITER = ',' RECORD_DELIMITER = '\n'
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  SKIP_HEADER = 1 ERROR_ON_COLUMN_COUNT_MISMATCH = TRUE
  EMPTY_FIELD_AS_NULL = FALSE ENCODING = 'UTF8';

SELECT f.$1::STRING AS customer_id, f.$2::STRING AS customer_name
FROM @INGEST_DB.RAW.RAW_S3/customers/batch-001/
  (FILE_FORMAT => 'INGEST_DB.RAW.CUSTOMERS_CSV_V1') f;
```

Test a quoted comma (`"Research, Inc."`), a quote inside a value, empty field, null token, CRLF file and a row with extra/missing fields. Don't weaken the production format based on one malformed file.

### C. Parquet: typed files

```sql
CREATE FILE FORMAT INGEST_DB.RAW.ORDERS_PARQUET_V1
  TYPE = PARQUET
  USE_LOGICAL_TYPE = TRUE
  USE_VECTORIZED_SCANNER = TRUE;

SELECT f.$1:order_id::STRING,
       f.$1:amount::NUMBER(18,2),
       f.$1:event_ts
FROM @INGEST_DB.RAW.RAW_S3/orders_parquet/batch-001/
  (FILE_FORMAT => 'INGEST_DB.RAW.ORDERS_PARQUET_V1') f;
```

Choose scanner/logical-type settings from producer-generated fixtures and benchmark realistic object sizes. Validate decimals, timezone/timestamp conversion, optional columns and nested fields. `USE_LOGICAL_TYPE = TRUE` is not a general schema evolution policy; typed target mapping is handled in the loading step.

### D. Uncompressed JSON array

```sql
CREATE FILE FORMAT INGEST_DB.RAW.ORDERS_ARRAY_V1
  TYPE = JSON COMPRESSION = NONE
  MULTI_LINE = TRUE STRIP_OUTER_ARRAY = TRUE;
```

Only use `STRIP_OUTER_ARRAY = TRUE` if the contract is a JSON array whose elements represent separate records. It changes record cardinality; verify expected rows against the producer manifest. For a single JSON object per line, keep it false.

## 5. Other production options (short form)

| Pattern | Tools and steps | Good fit | Limitation |
| --- | --- | --- | --- |
| Schema Registry + producer CI | Register schema/compatibility mode; generate fixtures; test Snowflake parser/mapping; publish contract version in manifest | Multiple producers and reviewed evolution | Registry does not automatically configure Snowflake formats or validate bytes in object storage |
| dbt source tests | Load immutable raw; test required fields, accepted values, relationships and uniqueness; alert on failures | Business and relational correctness after load | Runs after ingestion; cannot prevent malformed file parsing or prove complete delivery |
| Data quality DMFs | Attach supported system/custom metric functions to target tables; schedule and alert on volume/freshness/null/duplicate metrics | Ongoing warehouse-level quality monitoring | Measures table state, not producer completeness; scheduled metrics have cost/latency |
| CI smoke file | Deploy format to temporary schema; query representative fixture; assert selected output | Fast parser regression feedback | Synthetic fixture may not capture producer drift or cloud IAM |
| Directory-table inventory | Refresh or auto-refresh catalog, join file inventory to contract metadata | Need SQL inventory over many files | Catalog freshness is independent of parsing/manifest verification |
| Snowpipe error table | Enable `ERROR_LOGGING` on target before pipe; use the pipe's `ON_ERROR` policy; restrict `ERROR_TABLE(target)` | Need row-level rejected source and reason | Can contain sensitive full source rows; `CONTINUE` can partially load without Snowpipe error notifications |
| External orchestrator canary | Airflow/Dagster/ADF/Step Functions triggers a staged read/validation and stores evidence | Existing centralized workflow, multi-system dependencies | You own retries, concurrency, credentials and operational SLA |

## 6. Architecture decisions and trade-offs

| Decision | Default recommendation | Choose differently when | Cost / risk |
| --- | --- | --- | --- |
| Inline vs named format | Named versioned formats for recurring production contracts | One-off exploration or isolated query | More managed objects vs duplicated/hidden parser settings |
| One format per group vs dataset | Per dataset/contract version, even on one raw stage | All files share the same stable encoding and contract | More routing metadata vs wrong parser applied to sibling data |
| Mutate V1 vs create V2 | Create V2 and migrate consumers explicitly | A verified option-only change with no historical consumers and approved migration | Temporary duplicate objects vs changed semantics under existing pipes/jobs |
| Permissive vs strict parse | Preserve errors and reject/quarantine malformed rows/files | Source contract explicitly accepts replacement, nulling or lossy decoding | Fewer blocked loads vs invisible corruption |
| Raw JSON `VARIANT` vs typed-at-ingest | Preserve source record in raw; standardize downstream | Tight low-latency typed ingestion with schema ownership and replay evidence | More storage/compute later vs coupling to source schema now |
| Format ownership | Data producer owns contract; platform owns Snowflake deployment and compatibility gates | One team owns both producer and target consumers | Coordination vs unreviewed downstream breakage |

**Architecture insight:** the parser version belongs in the data contract and deployment route, not just a mutable Snowflake object name. A source file is replayable only if you retain both its bytes and the parsing rules that interpreted them.

## 7. Completion checklist

- [ ] For every dataset, identify encoding, compression, record boundary, quoting/null rules, character encoding, header policy and schema version.
- [ ] Use explicit named formats on the shared stage; demonstrate `orders` JSON and `customers` CSV separately.
- [ ] Test AWS and Azure objects under the same parser contract, with exact paths and fixture checks.
- [ ] Include malformed, boundary and schema-change fixtures; record expected row counts.
- [ ] Keep V1 while deploying/canarying V2; demonstrate rollback by changing the approved route.
- [ ] Monitor parser outcomes separately from `VERIFIED`, load status and business quality.
- [ ] Restrict and retain error-table evidence according to source-data sensitivity.

## References

- Snowflake: [CREATE FILE FORMAT](https://docs.snowflake.com/en/sql-reference/sql/create-file-format), [ALTER FILE FORMAT](https://docs.snowflake.com/en/sql-reference/sql/alter-file-format), [query staged files](https://docs.snowflake.com/en/user-guide/querying-stage), [COPY INTO table](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table).
- Snowflake: [semi-structured data loading](https://docs.snowflake.com/en/user-guide/semistructured-intro), [error logging for COPY and Snowpipe](https://docs.snowflake.com/en/user-guide/data-load-error-tables), [system data metric functions](https://docs.snowflake.com/en/user-guide/data-quality-system-dmfs).
- Related guides: [Stage and storage integration](04_stage_and_storage_integration.md), [files and delivery verification](01_files_in_object_storage.md), [late corrections and replay](02_late_data_corrections_and_replay.md).
