# Snowflake External Tables

For complete configuration and executable workflow examples, read the [external-table cookbook](Snowflake_external_tables_cookbook.md). It connects discovery to native ingestion and covers production validation, retries, corrections, deletes, scheduling, and operational checks.

## 1. Why This Topic Matters

Not every dataset should be loaded into native warehouse tables immediately.

Sometimes you need to:

- inspect files where they already live
- expose a raw or lightly structured dataset quickly
- avoid full ingestion before understanding the data
- query lake storage directly from Snowflake

That is where external tables fit.

They give Snowflake a table-like view over files in external storage.

The key phrase is table-like.

They are useful, but they are not the same as a fully managed warehouse table.

---

## 2. What An External Table Is

An external table is a read-only Snowflake object that exposes files in external storage through registered file-level metadata. Snowflake does not first copy those files into native table storage, and DML is not supported on an external table.

Instead, it keeps metadata about file locations and presents a queryable object.

Mental model:

- stage = access path to storage
- external table = queryable metadata layer above staged files

---

## 3. What It Is Good For

External tables are strong when you need:

- rapid exposure of lake files to SQL users
- low-friction access to raw or semi-structured data
- staged discovery before building a real ingestion model
- path-based partitioning over object storage

They are weaker when you need:

- heavy warehouse-optimized performance
- strong mutation semantics
- rich table lifecycle management
- stable modeled serving layers for many consumers

---

## 4. What It Is Not

An external table is not:

- a replacement for every raw ingestion table
- a strong curated serving layer by default
- a substitute for proper contracts and modeled schemas
- a magical way to get native-table performance on arbitrary files

If the dataset becomes central to reporting or joins, loading it into native tables or publishing it as Iceberg may be the better design.

---

## 5. Core Building Blocks

You usually need:

- storage integration
- external stage
- file format
- external table definition

```mermaid
flowchart LR
    subgraph CLOUD["Your cloud account"]
        B["S3 bucket<br/>company-raw/orders/"]
        IAM["IAM role trusted by Snowflake"]
    end
    subgraph SF["Snowflake"]
        SI["Storage integration<br/>raw_s3_int"]
        ST["External stage<br/>raw_orders_stage"]
        FF["File format<br/>ff_json_orders"]
        ET["External table<br/>ext_raw.orders_json"]
        WH["Virtual warehouse"]
    end
    SI -->|assumes| IAM
    IAM -->|"grants read"| B
    ST -->|uses| SI
    ET -->|LOCATION| ST
    ET -->|FILE_FORMAT| FF
    WH -->|"scans registered files at query time"| ET
```

Each object has one job: the integration holds trust, the stage holds the path, the file format holds parsing rules, and the external table holds column expressions plus the list of registered files. Data never moves into Snowflake storage.

### 5.1 Storage integration

Representative example:

```sql
CREATE OR REPLACE STORAGE INTEGRATION raw_s3_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = S3
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::123456789012:role/snowflake-raw-access'
  STORAGE_ALLOWED_LOCATIONS = ('s3://company-raw/');
```

Why it matters:

- keeps credentials out of ad hoc SQL
- makes bucket access a governed platform object

### 5.2 External stage

```sql
CREATE OR REPLACE STAGE raw_orders_stage
  URL = 's3://company-raw/orders/'
  STORAGE_INTEGRATION = raw_s3_int;
```

### 5.3 File format

```sql
CREATE OR REPLACE FILE FORMAT ff_json_orders
  TYPE = JSON;
```

---

## 6. Create An External Table

Representative JSON example:

```sql
-- METADATA$FILENAME is relative to the stage URL (s3://company-raw/orders/),
-- e.g. 'dt=2026-03-20/hour=10/part-0001.json'
CREATE OR REPLACE EXTERNAL TABLE ext_raw.orders_json (
    order_date DATE AS TO_DATE(SPLIT_PART(SPLIT_PART(METADATA$FILENAME, '/', 1), '=', 2)),
    order_id STRING AS (VALUE:order_id::STRING),
    customer_id STRING AS (VALUE:customer_id::STRING),
    order_ts TIMESTAMP_NTZ AS (VALUE:order_ts::TIMESTAMP_NTZ),
    amount NUMBER(18,2) AS (VALUE:amount::NUMBER(18,2)),
    status STRING AS (VALUE:status::STRING)
)
PARTITION BY (order_date)
WITH LOCATION = @raw_orders_stage
FILE_FORMAT = (FORMAT_NAME = ff_json_orders)
PATTERN = '.*[.]json';
```

What this does:

- points to files in the stage
- maps file content into columns
- derives a partition column from the file path; `PARTITION BY` lets filters on `order_date` skip files

Architecture note:

- file layout becomes part of table design
- if your folder naming is chaotic, your external table design will also be chaotic

---

## 7. Query Pattern

```sql
SELECT
    order_date,
    status,
    COUNT(*) AS orders_cnt,
    SUM(amount) AS total_amount
FROM ext_raw.orders_json
WHERE order_date >= '2026-03-01'
GROUP BY order_date, status
ORDER BY order_date, status;
```

This is useful for:

- fast validation
- raw-zone profiling
- operational debugging
- lightweight exploration before ingestion design is finalized

---

## 8. Metadata Columns Matter

Snowflake metadata columns are one of the most practical reasons to like external file-based patterns.

Important examples:

- `METADATA$FILENAME`
- `METADATA$FILE_ROW_NUMBER`

For other file properties, inspect external-table file metadata functions/views rather than assuming every storage property is an external-table pseudocolumn.

Representative example:

```sql
SELECT
    METADATA$FILENAME AS src_file,
    COUNT(*) AS row_cnt,
    MIN(order_ts) AS min_order_ts,
    MAX(order_ts) AS max_order_ts
FROM ext_raw.orders_json
GROUP BY METADATA$FILENAME
ORDER BY src_file;
```

Use cases:

- detect duplicate file delivery
- check whether late-arriving files landed
- explain strange data spikes to operators

---

## 8.1 Metadata Refresh And Freshness

External-table metadata registration is separate from the presence of files in object storage. You can manually synchronize it with `ALTER EXTERNAL TABLE ... REFRESH`; supported automatic refresh uses cloud event notifications. Validate notification registration, the `AUTO_REFRESH` setting, file patterns, stage location, and registration history when new files do not appear.

Registered-file changes and persisted query-result reuse are separate freshness concerns. A query can return an old persisted result if file changes have not been registered in external-table metadata. Confirm registration completed, then rerun the query and monitor end-to-end freshness.

Automatic refresh has notification and maintenance costs. Confirm the cloud-specific event setup and billing behavior for your account.

```mermaid
sequenceDiagram
    participant P as Producer
    participant S3 as Object storage
    participant N as Cloud event notification
    participant SF as Snowflake external table metadata
    participant U as Query user
    P->>S3: Write new file dt=2026-03-21/part-0001.json
    U->>SF: SELECT ... (before registration)
    SF-->>U: Rows from previously registered files only
    alt AUTO_REFRESH = TRUE
        S3->>N: Object-created event
        N->>SF: Notify Snowflake
        SF->>SF: Register new file
    else Manual refresh
        U->>SF: ALTER EXTERNAL TABLE ... REFRESH
        SF->>S3: List files under the stage location
        SF->>SF: Add new and remove deleted registrations
    end
    U->>SF: SELECT ... (after registration)
    SF-->>U: Rows now include the new file
```

The file existing in storage and the file being visible in Snowflake are two different events. Freshness incidents usually live in the gap between them: a missing notification, a pattern mismatch, or a refresh that never ran.

## 9. External Tables vs `COPY INTO`

This is a core architectural decision.

### External tables

Use when:

- you want to query files in place
- you are still exploring or lightly consuming data
- freshness comes from file visibility, not loaded tables

### `COPY INTO`

Use when:

- you want native Snowflake table performance
- you need stronger modeled raw tables
- the data becomes part of stable warehouse transformations

Short rule:

- external table = access without loading
- `COPY INTO` = ingest into warehouse-native operational tables

```mermaid
flowchart LR
    F["Files in object storage"]
    F --> ETP["External table<br/>files stay in place"]
    F --> CP["COPY INTO<br/>files loaded once"]
    ETP --> Q1["Every query reads raw files<br/>speed depends on file layout and format"]
    CP --> NT["Native table<br/>Snowflake storage and pruning metadata"]
    NT --> Q2["Queries read optimized native storage"]
```

The trade-off is paying ingestion and native-storage costs versus keeping queries dependent on external file scans. Repeated heavy queries often favor loading, but cache, query frequency, freshness, and file layout affect the measured result. `COPY INTO` tracks loaded files for duplicate-load prevention; that history is not a permanent business-level idempotency contract.

---

## 10. External Tables vs Snowflake-managed Iceberg

### External tables

- file-oriented access layer
- lighter governance semantics
- often best for raw exploration or simple query exposure

### Snowflake-managed Iceberg

- table-format contract above files
- stronger open-table semantics
- better fit for curated published datasets

If external tables help you read the lake, Iceberg helps you publish a real table in the lake.

---

For Parquet-only data, current Snowflake documentation also describes Parquet Direct as a preview read-only Iceberg option with automatic schema and partition inference. Treat preview availability and limitations as account- and release-dependent, and compare it with external tables before standardizing.

## 11. Good Architecture Pattern

Pattern:

- raw partner files land in object storage
- Snowflake external tables expose registered files for discovery and profiling
- once schema and quality rules are clear, `COPY INTO` loads them into native raw tables
- downstream models operate on native or curated publish tables, not directly on raw external files forever

Why this is strong:

- fast onboarding of new feeds
- controlled move from discovery to managed ingestion
- external tables stay at the boundary where they are most useful

```mermaid
flowchart LR
    P["Partner files land<br/>in object storage"] --> ET["External table<br/>discovery and validation"]
    ET --> V{"Schema and quality rules clear?"}
    V -->|"Not yet"| ET
    V -->|Yes| C["COPY INTO<br/>native raw table"]
    C --> M["Curated and mart models"]
    M --> BI["Dashboards and joins"]
    ET -.->|"avoid as permanent serving layer"| BI
```

The dotted edge is the anti-pattern from the next section: letting the discovery layer silently become the serving layer.

---

## 12. Bad Architecture Pattern

Pattern:

- external tables become the permanent main serving layer for dashboards, finance reporting, and complex joins

Why this is bad:

- performance depends heavily on raw file shape
- consumer contracts stay weak
- debugging file-layout drift becomes a business-facing problem
- transformations become too tightly coupled to lake path structure

External tables are often a boundary tool, not a final semantic layer.

---

## 13. Practical File Layout Rules

Strong layout example:

```text
s3://company-raw/orders/dt=2026-03-20/hour=10/part-0001.json
s3://company-raw/orders/dt=2026-03-20/hour=11/part-0001.json
s3://company-raw/orders/dt=2026-03-21/hour=09/part-0001.json
```

Why this is good:

- path-derived filters are understandable
- partition-like pruning is possible
- operational debugging is easier

Weak layout example:

```text
s3://company-raw/orders/final/new/latest/retry/fix1/file.json
```

Why this is bad:

- impossible to reason about logically
- path semantics are unstable
- partition expressions become brittle

```mermaid
flowchart TD
    Q["WHERE order_date = '2026-03-21'"] --> P{"Partition column derived from a stable path?"}
    P -->|"Yes, dt= folders"| G["Read only files under orders/dt=2026-03-21/"]
    P -->|"No, chaotic folders"| B["Read every registered file"]
    G --> GF["Fewer files, faster and cheaper"]
    B --> BF["Full scan, slower and costlier"]
```

Pruning only happens when the external table declares partition columns with `PARTITION BY`, computed from path parts such as `METADATA$FILENAME`. A stable folder convention is what makes that expression reliable.

---

## 14. Cookbook: Rapidly Expose A New Partner Feed

Scenario:

- a partner drops daily JSON files in S3
- analysts want same-day visibility
- engineering does not yet trust the schema enough to model a raw ingestion table immediately

Recipe:

1. Create storage integration and stage.
2. Create a JSON file format.
3. Define an external table with explicit casts.
4. Profile row counts, null rates, and filename-level distribution.
5. Once the feed stabilizes, move to `COPY INTO` native raw tables.

Representative profiling query:

```sql
SELECT
    order_date,
    COUNT(*) AS rows_cnt,
    COUNT_IF(order_id IS NULL) AS null_order_id_cnt,
    COUNT(DISTINCT METADATA$FILENAME) AS files_cnt,
    SUM(amount) AS gross_amount
FROM ext_raw.orders_json
GROUP BY order_date
ORDER BY order_date;
```

Why this recipe works:

- exploration happens quickly
- ingestion design is based on real feed behavior
- the team avoids locking a bad schema into native tables too early

---

## 15. Cookbook: Build A Controlled Raw Ingestion Handoff

Scenario:

- external table already exists
- now the feed is stable enough for managed warehouse ingestion

Recipe:

The following is a one-time illustration, not a production retry/replay implementation. Repeating the `INSERT` duplicates rows; recreating a native table discards its previous state. For the complete controlled workflow, use the [production ingestion recipe](Snowflake_external_tables_cookbook.md#5-production-native-ingestion-validate-then-publish).

```sql
CREATE OR REPLACE TABLE raw.orders_ingested (
    order_id STRING,
    customer_id STRING,
    order_ts TIMESTAMP_NTZ,
    amount NUMBER(18,2),
    status STRING,
    src_file STRING,
    load_ts TIMESTAMP_NTZ
);

INSERT INTO raw.orders_ingested
SELECT
    order_id,
    customer_id,
    order_ts,
    amount,
    status,
    METADATA$FILENAME,
    CURRENT_TIMESTAMP()
FROM ext_raw.orders_json
WHERE order_date = CURRENT_DATE - 1;
```

This handoff is useful when you want:

- stable warehouse tables for joins and downstream transforms
- explicit ingestion timestamps
- a starting point for implementing replay, not replay safety by itself

Do not use successful external scans as the only completeness check. Snowflake documents that file scanning errors can skip files or return partially scanned rows. The cookbook's production path loads an explicit file manifest into native landing storage with `ON_ERROR = ABORT_STATEMENT`, validates the batch, and only then publishes it.

---

## 16. Common Failure Modes

### 1. Using external tables as a permanent substitute for modeling

Result:

- weak semantic layer

### 2. Ignoring file layout design

Result:

- poor partition pruning and hard debugging

### 3. No cast discipline

Result:

- type ambiguity leaks into downstream logic

### 4. No boundary between exploration and production

Result:

- ad hoc raw access becomes accidental production architecture

---

## 17. Decision Heuristics

Choose external tables when:

- you need fast raw exposure
- the dataset is still exploratory or boundary-facing
- you want SQL access before full ingestion modeling

Choose native raw tables when:

- the data is operationally important inside Snowflake
- downstream joins and transformations depend on it heavily
- you need stronger performance and data-management control

Choose Snowflake-managed Iceberg when:

- the output should stay open-format as a durable published table

---

## 18. Interview-Ready Summary

Strong short answer:

> I use external tables when I need governed SQL access to files in object storage without immediately loading them into native Snowflake tables. They are strong for discovery, raw-zone exposure, and boundary access. I do not treat them as the default final serving layer for core analytics models.

Architect takeaway:

- external tables are excellent at exposing files
- native tables are excellent at powering warehouse operations
- Iceberg is better when the business need is an open managed table, not just file access