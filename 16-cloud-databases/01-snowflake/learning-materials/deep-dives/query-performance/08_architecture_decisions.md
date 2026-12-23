# Snowflake Performance Architecture Decisions

There is no single architecture that maximizes performance for every query and every cost envelope. A sound decision starts with the service objective, workload shape, data contract, and operating capacity. Each decision below gives a default fit, alternatives, evidence to collect, hidden costs, and conditions that would change the recommendation.

## Decision Template

For a real design, record:

- consumer and service objective (latency, freshness, concurrency, completeness)
- data size, growth, mutation rate, and query pattern
- selected option and credible alternative
- expected effect and the metric that will prove/disprove it
- storage/compute/maintenance cost and responsible owner
- rollback or re-evaluation trigger

```mermaid
flowchart LR
    A["Consumer and SLA"] --> B["Workload and data shape"]
    B --> C["Selected option and<br/>credible alternative"]
    C --> D["Expected effect and<br/>proving metric"]
    D --> E["Cost and owner"]
    E --> F["Rollback or<br/>re-evaluation trigger"]
    F -.->|"Trigger fires"| A
```

## 1. Snowflake Native Table Or External Table?

**Scenario:** A partner drops files into cloud storage; Snowflake analysts need fast access.

| Option | Choose it when | Trade-off |
| --- | --- | --- |
| External table | Discovery, profiling, or lightweight file access is the requirement | Read-only; file layout and metadata refresh remain on the query path |
| Native Snowflake table | Data becomes a reliable Snowflake serving or transformation contract | Adds ingestion, storage, replay, and quality responsibilities |
| Iceberg | A real shared open-table contract is required | Adds catalog, metadata, storage, and maintenance boundaries |

**Default:** use an external table as a discovery boundary, then load validated data into native tables if repeated joins/BI need a stable Snowflake serving layer. Do not keep both layers automatically if one is enough.

**Measure:** external bytes/list time and refresh freshness versus native scan, query latency, ingestion cost, and replay success. Include the data completeness SLA.

### What the External-to-Native Transition Actually Does

**Discovery** means inspecting schema, key frequencies, nulls, duplicates, and delivery completeness before committing to an ingestion contract. A storage integration grants cloud access, an external stage identifies the path, and an external table registers file metadata and exposes rows through a file format and virtual columns. The warehouse reads registered external files at query time; creating or refreshing the external table does not copy their rows into native storage.

**Lightweight access** means occasional, selective reads whose measured latency and completeness requirements can be met in place. There is no native duplicate to maintain, but warehouse compute, file access, transfer, and metadata maintenance still cost money. Refresh registers file changes; automatic refresh requires supported cloud notifications and is not a guarantee that a complete business batch has arrived.

**Validated and reused often** means the team has an explicit schema, grain, quality and delivery contract, and repeated BI or transformation work justifies a managed ingestion path. Create a separate native table and load it from the stage with `COPY INTO`, or, for a controlled one-time handoff, read the external table with `INSERT ... SELECT`. This is not an in-place table conversion, and an external table is not a prerequisite for `COPY INTO`. Subsequent native queries read Snowflake micro-partitions rather than the partner's source files.

Production promotion must cover file/row completeness, retry-safe ingestion, corrections, late data, and an atomic publication boundary. A successful external `SELECT` alone is not validation: Snowflake documents that scanning errors can skip a file or return only its scanned portion. Do not silently turn exploration into a critical serving pipeline.

[External-table cookbook: cloud configuration, manual/automatic refresh, Parquet, and production native ingestion](../iceberg-and-external-tables/Snowflake_external_tables_cookbook.md)

```mermaid
flowchart TD
    A["Partner files land in cloud storage"] --> B{"Main requirement"}
    B -->|"Discovery or lightweight access"| X["External table"]
    B -->|"Repeated joins and BI"| N["Native table"]
    B -->|"Shared open-table contract"| I["Iceberg"]
    X -->|"Validated and reused often"| N
```

## 2. Native Table Or Snowflake-Managed Iceberg?

**Scenario:** Snowflake is the transformation authority; a Spark/Trino engine wants the same curated dataset.

- **Native table:** simplest Snowflake-centered serving. Best default when Snowflake is the only required consumer.
- **Snowflake-managed Iceberg:** Snowflake owns the Iceberg catalog state; table files can use Snowflake-managed storage or an external volume. Consider it when external engines need the same schema and committed Iceberg snapshots, not a separately exported copy.
- **Separate exports:** keep native serving and publish versioned files when consumers need a periodic extract rather than shared table state.

**How Spark or Trino connects:** configure an Iceberg REST catalog pointing to the Snowflake account's **Horizon Catalog** endpoint (`https://<account_identifier>.snowflakecomputing.com/polaris/api/catalog`). The REST parameter `warehouse` selects the Snowflake **database**, not a compute warehouse. Horizon checks the client's Snowflake role and returns table metadata and, when supported and requested, temporary storage credentials. For the direct-read path, the external engine reads the snapshot's files from object storage and executes the query on its own compute. No separate catalog or copy is required. Native Snowflake tables are not exposed through this Iceberg API.

[Horizon Catalog walkthrough: Snowflake setup, REST, Spark, and Trino](../iceberg-and-external-tables/Snowflake_Horizon_Catalog_cookbook.md)

**Recommendation:** use native tables until cross-engine table semantics are a concrete requirement. Use Snowflake-managed Iceberg for a stable, versioned publish boundary, not for every staging table.

**Measure:** Snowflake scan/write performance, external-engine behavior, file/metadata layout, egress, storage and maintenance, schema compatibility, and consumer count. Verify the supported external-engine catalog path for the account.

```mermaid
flowchart TD
    A{"Do other engines need the<br/>same curated table state?"} -->|"No"| N["Native table"]
    A -->|"They need snapshots only"| E["Native table plus file exports"]
    A -->|"Yes, supported route exists"| I["Snowflake-managed Iceberg<br/>at a stable publish boundary"]
```

## 3. Snowflake-Managed Or Externally Managed Iceberg?

**Scenario:** Multiple engines need one authoritative Iceberg table.

- **Snowflake-managed:** Snowflake owns catalog state and supported lifecycle operations. Storage may be Snowflake-managed or customer-managed.
- **Externally managed:** a remote catalog owns table metadata and retention; Snowflake participates via a supported integration.

**Recommendation:** let the platform that already owns the Iceberg catalog remain authoritative. If Snowflake is the publishing authority, Snowflake-managed is a candidate. Avoid two catalogs claiming ownership of the same table.

**Measure:** commit/refresh latency, conflict behavior, catalog availability, schema evolution, delete/maintenance support, and recovery ownership. Current externally managed write capabilities vary by catalog, REST integration, table spec version, storage, and account.

## 4. Natural Clustering Or A Clustering Key?

**Scenario:** A large fact table is scanned by recurring date or tenant filters.

- **Natural clustering:** preserve a useful ingestion order and measure pruning first.
- **Clustering key:** consider when repeated query profiles show that overlap blocks pruning and the table/workload can repay maintenance.
- **Model or partition differently:** choose when the workload is diverse or a single key cannot serve the dominant consumers.

**Recommendation:** do not add a key by table size alone. Profile representative predicates, check clustering information, and estimate automatic-clustering cost. Clustering keys are not traditional indexes and can increase maintenance after DML.

**Example signal:** for a date-filtered query, compare `PARTITIONS_SCANNED` with `PARTITIONS_TOTAL`, bytes scanned, and actual selected rows before and after a key change.

**Change the decision if:** the table's natural layout changes, query mix shifts, or maintenance cost outweighs saved query work.

## 5. Clustering, Search Optimization, Or No Additional Structure?

**Scenario:** A customer table is large and filters by date, customer ID, and order status.

- **Clustering:** suited to repeated predicates where locality/range pruning can improve.
- **Search Optimization:** consider for supported selective lookup patterns where normal pruning leaves too much scan.
- **No added structure:** prefer when current latency/SLA is met or the workload is broad.

**Recommendation:** select by predicate shape and evidence, not by high cardinality alone. A month-wide date report and a point lookup by ID are different workloads and may need different designs.

**Measure:** query frequency, selectivity, partitions/bytes scanned, Search Optimization eligibility and usage, service/maintenance cost, and table change rate.

```mermaid
flowchart TD
    A{"SLA met today?"} -->|"Yes"| NO["No added structure"]
    A -->|"No"| B{"Predicate shape"}
    B -->|"Recurring range or locality filter"| C["Test clustering key"]
    B -->|"Selective point lookup"| S["Test Search Optimization"]
    B -->|"Broad scan of most data"| W["No added structure<br/>revisit model or compute"]
    C --> V["Compare query savings<br/>with maintenance usage"]
    S --> V
```

## 6. Query-Time Aggregation, Materialized View, Or Aggregate Table?

**Scenario:** A dashboard repeatedly runs a costly aggregation over the same base data.

- **Query-time:** simplest for low-frequency or already-fast requests.
- **Materialized view:** consider for supported repeated query patterns when automatic maintenance is worth its storage/refresh costs and edition restrictions.
- **Aggregate table:** use when the team needs explicit grain, tests, release control, or a broader stable data product.

**Recommendation:** start from consumer grain/freshness and profile. Pick the least complex option that meets the SLA. Avoid precomputing data nobody consumes.

**Example:** if dashboard users need daily revenue by region, state the grain (`order_date, region`) and compare the baseline query with the maintained aggregate's refresh and read cost.

## 7. Dynamic Tables, Tasks, dbt, Or Full Rebuild?

**Scenario:** SQL transformations need a freshness target, with some workflows extending outside Snowflake.

- **Dynamic tables:** declarative table-shaped transformations with a freshness target and supported query shape.
- **Streams/tasks:** explicit native change-processing and procedural control.
- **dbt:** code review, tests, lineage, docs, and deployment for SQL transformation projects.
- **Airflow/external orchestration:** cross-system dependencies, sensors, retries, and end-to-end operational state.
- **Full rebuild:** often simplest for small datasets and relaxed freshness.

**Recommendation:** choose one system to own scheduling, retries, and incident state. A Snowflake feature can own an internal subgraph while an external orchestrator owns the broader workflow, provided responsibilities are explicit.

**Measure:** actual lag, refresh duration/failures, compute consumption, correctness after late data, and consumer SLA—not just configured target lag.

## 8. Bigger Warehouse, Multi-Cluster, Or Workload Isolation?

**Scenario:** Query latency worsens during a high-concurrency window.

- **Resize up:** candidate for one execution-bound query that needs more compute/memory.
- **Multi-cluster:** candidate for supported workloads with concurrency queueing.
- **Separate warehouses:** candidate when workload classes need independent latency, schedule, ownership, or access.
- **SQL/data change:** first choice when an avoidable scan, fan-out, or spill dominates.

**Recommendation:** diagnose whether time is in queue or execution. Multi-cluster is not a general single-query speedup; a bigger warehouse is not a universal concurrency fix.

**Measure:** `QUEUED_OVERLOAD_TIME`, `QUEUED_PROVISIONING_TIME`, execution time, warehouse load, concurrency distribution, and usage. Compare whole-workload cost and SLA.

```mermaid
flowchart TD
    A{"Where is the time?"} -->|"Provisioning queue"| P["Review auto-suspend and resume"]
    A -->|"Overload queue"| B{"Mixed workload classes?"}
    B -->|"Yes"| SEP["Separate warehouses"]
    B -->|"No, one class at peak"| MC["Multi-cluster if eligible"]
    A -->|"Execution"| C{"Avoidable scan,<br/>fan-out or spill?"}
    C -->|"Yes"| SQ["SQL or data change first"]
    C -->|"No"| UP["Resize up and A/B test"]
```

## 9. Auto-Suspend And Local Cache Policy

**Scenario:** Interactive queries repeat against the same table, but the warehouse has long idle periods.

- **Short auto-suspend:** saves idle compute; can increase resume latency and lose warm local data cache.
- **Longer running window:** may improve repeat-read latency; costs more during idle periods.
- **Persisted result reuse:** separate mechanism; eligible queries may avoid re-execution even if warehouse local cache is cold.

**Recommendation:** set policy from request arrival patterns, user SLA, and measured cost. Benchmark cold and warm runs separately; do not keep expensive compute running just to preserve cache without evidence.

## 10. CTE, Temporary Table, Or Maintained Model?

**Scenario:** Several reports repeatedly scan and aggregate the same orders, and their consumers can use a shared daily grain.

- **CTE:** best starting point for clarity; optimizer behavior is plan-dependent.
- **Temporary/intermediate table:** consider if profile proves repeated work and the materialization can be reused enough to cover write/storage/lifecycle cost.
- **Maintained model:** a durable, named table or view whose definition is version-controlled, deployed, tested, and owned as a data product. It is a modeling and operating pattern, not one Snowflake object or feature. Choose it when the logic and grain form a shared data contract, not just a local query optimization.

**Recommendation:** do not use “CTEs are always recomputed” as a rule. Check the actual operator graph and compare total pipeline plus consumer cost.

### What "Maintained Model" Means In Practice

A maintained model has an explicit grain, a stable schema and owner, and a process that keeps its definition and, when materialized, its data current. An ordinary view is a maintained definition but still computes from its sources at query time; a maintained table stores results that a job or Snowflake feature refreshes. For example, if multiple dashboards need daily revenue by region, publish one table at grain `(order_date, region)` rather than making each dashboard repeat the same join and aggregation.

One implementation is a dbt table model, rebuilt on a schedule or deployment:

```sql
-- models/mart/daily_revenue_by_region.sql
{{ config(materialized='table') }}

SELECT
    order_date,
    region,
    SUM(net_amount) AS revenue,
    COUNT(*) AS order_count
FROM {{ ref('fct_orders') }}
GROUP BY order_date, region
```

Consumers then query the maintained result:

```sql
SELECT order_date, region, revenue, order_count
FROM {{ ref('daily_revenue_by_region') }}
WHERE order_date >= DATEADD(day, -30, CURRENT_DATE());
```

The dbt job (or another orchestrator) owns deployment and rebuild cadence; the table does not update itself merely because it is queried. `materialized='table'` is a straightforward full-rebuild example, not a recommendation to rebuild a large model every few minutes. Incremental dbt models can reduce refresh work, but must correctly handle late-arriving orders, corrections, deletes, and every affected aggregate group. Define the source change contract and backfill policy before choosing an incremental strategy.

Other implementations can use a Snowflake Dynamic Table, a materialized view, or a scheduled table-building workflow. These mechanisms have different refresh semantics and restrictions; they are implementation choices for the maintained result, not synonyms for "maintained model." Choose based on who owns refresh, what query shape is supported, required freshness, and whether automatic or explicit maintenance control is needed.

| Use a maintained model when | Keep computation at query time when |
| --- | --- |
| Multiple consumers reuse the same stable business logic and grain. | The query is one-off, cheap, low-frequency, or consumer-specific. |
| Repeated scan/join/aggregation cost or latency is measured and materialization meets the freshness target. | The base query already meets the SLA, or refresh/storage cost exceeds the avoided query cost. |
| A team can own schema changes, tests, backfills, freshness alerts, and incidents. | No owner exists for data correctness and refresh failures, or the result becomes stale before consumers can use it. |

For a view, the main benefits are a reusable, governed definition and consistent semantics; it does not by itself avoid the underlying scan or aggregation. For a stored result, work shifts rather than disappears: consumers may read a smaller/faster table, while the platform pays for storage and refresh compute and accepts some refresh lag. Compare refresh duration/failures and credits plus storage with aggregate downstream query volume, p95 latency, and cost. Test row grain, totals against the source, freshness after late data, and behavior after corrections. If consumers need different grains or freshness contracts, one shared model may not fit all of them.

```mermaid
flowchart TD
    A["Costly subquery referenced several times"] --> B["Start with a CTE"]
    B --> C{"Profile shows repeated<br/>expensive work?"}
    C -->|"No"| K["Keep the CTE"]
    C -->|"Yes"| D{"Shared data contract?"}
    D -->|"Yes"| M["Maintained model<br/>shared data contract"]
    D -->|"No"| T["Temporary table if reuse covers<br/>write, storage and lifecycle cost"]
```

## 11. Window Function, Self-Join, Or Pre-Aggregation?

**Scenario:** A query computes previous-row values, rolling metrics, or latest record per entity.

- **Window:** candidate for ordered row-relative logic with a clear partition and tie-breaker.
- **Self-join:** can remain valid when the relationship is not a simple row sequence or a selective lookup is better.
- **Pre-aggregation:** candidate when consumers repeatedly need a coarser grain.

**Recommendation:** select by semantics and measured partition/sort/join work. Window functions can spill on large/skewed partitions; a self-join can multiply rows. Validate row grain and edge cases.

## 12. External Files, Native Tables, Or Iceberg For A Data Product?

**Scenario:** A growing Parquet feed is queried by Snowflake and an external engine.

**Options:** external table for file discovery; native table for Snowflake operational serving; Snowflake-managed Iceberg for Snowflake-owned open-table publishing; externally managed Iceberg when another catalog owns the table.

**Recommendation:** assign one authority for freshness, metadata, schema evolution, retention, and recovery before selecting the format. External table access is not equivalent to Iceberg snapshot semantics.

**Measure:** file count/sizing, row groups, external bytes, refresh registration, native ingestion/replay cost, Iceberg snapshot/maintenance behavior, cross-region egress, and consumer query latency.

## Decision Record Example

```text
Decision: Keep the finance mart native; publish only the curated ML contract as Iceberg.
Requirement: Snowflake BI needs low-latency joins; Spark needs the same daily contract.
Alternative: Make every staging and mart table Iceberg.
Why rejected: No external consumers for internal models; extra catalog/storage maintenance.
Evidence: Query Profile, measured refresh lag, storage/egress estimate, Spark compatibility test.
Revisit when: Another engine needs an internal model or the BI SLA changes.
```

This is the expected standard for architecture answers: state the fit, alternative, consequence, measurement, and trigger—not just the feature name.
