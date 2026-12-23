# Optimization Features and Hidden Costs

Optimization features move work to a different place or time. Evaluate their benefit across the full workload: query latency, freshness, concurrency, storage, maintenance, serverless usage, and operating ownership.

## Decision Rule

Before enabling a feature, answer four questions:

1. What measured bottleneck does it address?
2. Which query shapes and tables are eligible?
3. What recurring storage, compute, refresh, or administration cost does it add?
4. Who monitors the feature and decides when to remove or retune it?

A feature that makes one benchmark faster can still worsen total platform cost or operational reliability.

This guide is for readers who can inspect a Query Profile and identify a workload's filters, joins, and frequency. The examples describe candidates to test, not guaranteed improvements. Feature availability, supported SQL, and pricing can depend on edition, table type, region, and release; check the linked documentation before making changes.

```mermaid
flowchart TD
    S{"Where does measured time go?"} -->|"Queue"| Q{"Queue type"}
    Q -->|"Overload"| MC["Isolation, scheduling,<br/>or eligible multi-cluster"]
    Q -->|"Provisioning"| AS["Auto-suspend and resume policy"]
    S -->|"Execution"| E{"Dominant evidence"}
    E -->|"Avoidable scan, fan-out, spill"| SQ["Fix SQL or data shape first"]
    E -->|"Weak pruning, recurring stable filter"| CK["Clustering key"]
    E -->|"Selective lookup scans too much"| SO["Search Optimization"]
    E -->|"Same supported aggregate repeated"| MV["Materialized view<br/>or aggregate table"]
    E -->|"Eligible scan-heavy portion"| QA["Query Acceleration"]
    E -->|"Table-shaped transform with lag target"| DT["Dynamic table"]
    E -->|"Compute or memory bound after review"| UP["Larger warehouse"]
```

Every leaf is a candidate to test against a baseline, not a final answer.

## 1. Clustering Keys And Automatic Clustering

### What it changes

Snowflake uses micro-partition metadata for pruning. A clustering key can improve data locality for selected dimensions on supported tables, helping repeated filters or joins scan fewer partitions when natural load order is insufficient. Automatic clustering maintains the layout and consumes compute.

### Consider it when

- a large table serves recurring selective predicates on stable dimensions
- Query Profile shows repeated poor pruning for those workloads
- clustering information indicates overlap that can plausibly be improved
- expected workload savings exceed reclustering and storage costs

### Avoid it when

- natural clustering already meets the service objective
- query volume is low or predicates vary widely
- the table changes rapidly and maintenance churn would be high
- the only argument is that a table is “large” or has a high-cardinality column

Measure workload query history, partitions scanned, clustering depth/overlap, table growth and DML, and automatic-clustering usage. Clustering depth is a diagnostic aid, not a standalone pass/fail score. Query performance and cost are the final evidence.

**Example:** A daily report filters a multi-year event table to one tenant and one week, but repeatedly scans most partitions. Compare the current natural layout with a candidate key such as `(tenant_id, event_date)`. For a monthly report that already reads most rows, leave the layout alone unless other queries benefit.

### Rules and limitations

- Choose columns or expressions from **recurring selective predicates**, then consider common join columns. Check cardinality, column order, data distribution, and the actual workload rather than choosing a key by convention.
- Snowflake recommends generally limiting a key to three or four expressions and ordering multiple columns from lower to higher cardinality. These are starting points, not proof that a particular key will work.
- Reclustering is asynchronous and rewrites micro-partitions when Snowflake determines maintenance is useful. Defining a key does not immediately produce an optimally clustered table or guarantee a particular plan.
- Clustering keys are not supported on hybrid tables. For a table with frequent changes, compare read savings with maintenance under its real DML rate. Check the applicable clustering implementation and billing model: Classic and Optima differ.

**Trade-offs:** Better locality can reduce scan work for a family of predicates, but initial and ongoing clustering require compute. Rewritten partitions can also increase retained storage, and a key chosen for one workload may not help another.

**When to use:** Many users repeatedly filter a large event table by tenant and a narrow date range; profile evidence shows poor pruning despite selective filters. Test a key on a representative copy and compare the workload before enabling it broadly.

**When not to use:** The same event table is queried mainly for full-history reports and natural load order already meets the SLA. Reclustering would add maintenance without avoiding much of the required scan.

**Verification:** Compare result sets, partitions scanned versus total, elapsed and execution time, and warehouse plus automatic-clustering usage over representative reads and writes. Revisit the key if predicates or DML volume change; clustering depth alone is not the acceptance criterion.

> **Senior insight:** Cluster for a measured family of selective access patterns, not for table size alone.

For the detailed mechanism, key selection, SQL, measurement, and lifecycle, see [Clustering and Pruning](10_clustering_and_pruning.md).

## 2. Search Optimization Service

Search Optimization can improve supported selective lookup patterns by maintaining search access paths. It is often considered for selective point lookups where ordinary pruning leaves too much scan work. It is not a universal index and does not replace good table design.

Evaluate:

- the exact predicate and data type
- query frequency and selectivity
- query-profile evidence before and after enablement
- search-optimization storage/maintenance usage
- supported expressions, join forms, table types, edition, and account availability

A highly selective lookup can be a candidate; broad range scans or unsupported query shapes may not benefit. Confirm eligibility in current Snowflake documentation and test the actual workload.

**Example:** A support tool retrieves a few records by `customer_id`; test Search Optimization if normal pruning scans many partitions. A report that reads every order in a month is a different shape and is not a reason to enable it.

### Rules and limitations

- Match a supported predicate and data type to the access method and columns or semi-structured paths actually used. Search Optimization has multiple supported patterns, including selected equality, substring, and semi-structured predicates; support is not identical for every expression.
- An expression can prevent an access path from being used. For example, Snowflake documents that casting a table column in a predicate can prevent search optimization for that predicate, while casting the constant may remain eligible. Verify the actual plan.
- Building the search access path runs in the background. Queries are not accelerated by that path until its initial build completes; check `search_optimization_progress` in `SHOW TABLES` before benchmarking. Subsequent updates can temporarily reduce acceleration without changing query correctness.
- Check edition, table type, supported operations, and current documentation. Search Optimization is not a substitute for checking normal pruning, and its use by the optimizer is not guaranteed.

**Trade-offs:** Selective lookups can skip more partitions, but the access path consumes storage and serverless maintenance compute. High data churn or enabling unnecessary columns can increase costs.

**When to use:** The support tool repeatedly looks up a small number of orders by `customer_id`, and Query Profile shows that normal pruning still scans many partitions. Test the supported equality access path for that column.

**When not to use:** The same `orders` table primarily supports a month-end report that needs most rows for the month. Maintaining a lookup path is unlikely to remove the required broad scan; consider layout or a maintained aggregate instead.

**Verification:** After the access path is built, compare identical lookup results, scan metrics, p50/p95 latency, and service storage and maintenance costs across representative lookup values and DML rates. Remove or narrow the configuration if benefit does not justify maintenance.

> **Senior insight:** A selective lookup is a candidate, not a guarantee: predicate shape, access-path readiness, and optimizer choice all matter.

For access paths, eligibility, configuration, joins, `VARIANT` paths, monitoring, and cleanup, see [Search Optimization](11_search_optimization.md).

## 3. Materialized Views

A materialized view stores a maintained precomputed result for supported query patterns. It can reduce repeated work for frequently executed queries, but adds storage and refresh/maintenance cost and is subject to eligibility and edition requirements. Materialized views, including those over external tables, require Enterprise Edition or higher; verify current edition and feature conditions.

Compare a materialized view with:

- a native aggregate table refreshed by a pipeline
- a dynamic table with an explicit target lag
- a dbt model or scheduled transformation
- keeping the source query if it is already within SLA

**Example:** A repeatedly queried dashboard aggregate may fit a supported materialized view when consumers need the same calculation. Choose an explicit aggregate table instead when the team needs custom late-data handling, release-controlled logic, or a broader tested data contract.

Measure refresh cost, storage, query rewrite or usage, freshness, and the set of consumers. Do not equate “heavy query” with “materialized view candidate” without a repeated workload and supported definition.

### Rules and limitations

- A materialized view (MV) is based on **one table**. Its definition cannot contain joins, including self-joins, or read another view, dynamic table, or hybrid table. A query *using* an MV can still join it to other tables.
- Supported definitions include filters, projections, and a documented subset of aggregates, such as `SUM`, `COUNT`, `AVG`, `MIN`, and `MAX`. All `GROUP BY` keys must appear in `SELECT`. Window functions, `HAVING`, `ORDER BY`, `LIMIT`, nested subqueries, and user-defined functions are not supported in the MV definition; check the current list for other restrictions.
- Expressions must be deterministic. Avoid expressions whose meaning depends on session parameters; make types and conversions explicit where necessary.
- Snowflake maintains an MV in the background. If maintenance is behind, a query can combine up-to-date MV data with newer base-table data, preserving current results but potentially taking longer. There is no user-defined target lag like a dynamic table's. For an external table, file metadata must first be refreshed for source changes to be visible.
- Consumers can query the MV explicitly, or the optimizer can rewrite a compatible base-table query to use it. Rewrite is not guaranteed: inspect `EXPLAIN` or Query Profile. A filtered MV must cover the rows and columns needed by the query.
- Direct `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `COPY`, and `TRUNCATE` on an MV are not supported. `SUSPEND` stops both maintenance and use until `RESUME`; invalidation errors must be resolved rather than ignored.
- The creator needs `CREATE MATERIALIZED VIEW` on the schema and `SELECT` on the base table. Grant consumers appropriate access to the MV and its database/schema; do not assume base-table grants transfer to the view.

**Context:** A dashboard repeatedly calculates daily sales by region from a large `orders` table. Assume `order_date` is a `DATE`, `amount` is numeric, and the dashboard needs only this aggregate. Use a disposable schema and an authorized role; creating the MV incurs storage and maintenance charges.

**Bad approach**

Create an MV because one large query is slow, without checking whether the same calculation recurs or whether changes to `orders` make maintenance expensive.

**Why bad:** Materialization moves aggregation work to creation and maintenance; it does not eliminate it. Frequent changes can cost more than the work avoided by occasional reads.

**Good approach**

First measure the repeated dashboard workload, then test this single-table definition against the same source data:

```sql
CREATE MATERIALIZED VIEW sales_daily_mv AS
SELECT
    order_date,
    region,
    SUM(amount) AS revenue,
    COUNT(*) AS order_count
FROM orders
GROUP BY order_date, region;

SELECT order_date, region, revenue, order_count
FROM sales_daily_mv
WHERE order_date >= '2026-01-01' AND order_date < '2026-02-01';
```

**Why good:** If the aggregate is much smaller than `orders` and is read repeatedly, consumers can avoid recomputing the same aggregation. Snowflake maintains it as the source changes, but actual benefit and rewrite eligibility must be measured.

**When to use:** The dashboard runs this supported single-table aggregate frequently, the source changes relatively infrequently, and the measured read benefit exceeds maintenance and storage costs.

**When not to use:** If the dashboard needs a join to a customer dimension inside the materialized definition, this MV cannot express that join. A dynamic table or explicitly maintained aggregate table may fit; compare their freshness, correctness, and operational costs. For an infrequent, already-fast report, keep the query-time calculation.

**Trade-offs:** MV storage and serverless maintenance add cost; changes and reclustering on the base table can increase that cost. Compared with a manually maintained aggregate, the definition is more restricted but maintenance is managed by Snowflake.

**Verification:** Compare the same dashboard results and workload before and after, with consistent warehouse and cache conditions. Check the selected object in Query Profile or `EXPLAIN`, read latency, storage, and `MATERIALIZED_VIEW_REFRESH_HISTORY` usage. Use `SHOW MATERIALIZED VIEWS` to inspect `REFRESHED_ON` and `BEHIND_BY`; lagging maintenance is not by itself stale query results. Drop the test MV after the experiment.

> **Senior insight:** An MV is a maintained read optimization, not a free cache or a general-purpose transformation pipeline.

## 4. Query Acceleration Service

Query Acceleration Service can provide additional serverless compute for eligible portions of supported queries. It can be a candidate for scan-heavy workloads with selective filtering where the accelerated work is useful, but it does not repair incorrect joins, excessive output, or an unsuitable table contract.

Evaluate eligibility, query acceleration history, bytes/partitions accelerated, latency, and serverless charges. Compare QAS with query rewrite, clustering, Search Optimization, and a different warehouse configuration. Confirm edition and account availability before recommending it.

**Example:** A selective scan-heavy query may be a QAS candidate if it is eligible and execution-bound. If the same query's elapsed time is dominated by overload queueing, first evaluate scheduling, isolation, or concurrency scaling instead.

### Rules and limitations

- QAS offloads eligible portions of a query to shared serverless compute; it does not accelerate every operator or guarantee a speedup. Eligible patterns include some large scans with selective filters or aggregation and some large data-modification operations.
- Eligibility depends on the plan and warehouse, not a fixed scan-size threshold. Too few partitions, insufficient selectivity, high-cardinality grouping, or nondeterministic functions can make a query ineligible. Use `SYSTEM$ESTIMATE_QUERY_ACCELERATION('<query_id>')` and `QUERY_ACCELERATION_ELIGIBLE` as screening tools, not performance guarantees.
- Enablement is warehouse-level; check the current setting before changing it because QAS is enabled by default for some newly created warehouse types. Server availability can affect the outcome.
- Set and monitor `QUERY_ACCELERATION_MAX_SCALE_FACTOR` as a limit on the QAS resource rate. A value of `0` removes the upper bound; it does **not** disable QAS or set zero spending.

**Trade-offs:** Parallel serverless work can reduce execution latency for eligible scan portions, but it adds separately billed usage and can produce variable improvements. It does not repair fan-out or eliminate queueing.

**When to use:** A recurring investigative query scans many partitions with a selective filter, misses its latency objective, and is reported as eligible. Compare the same workload with QAS off and on, including accelerated partitions and serverless credits.

**When not to use:** The same workload is slow because queries wait in an overload queue while execution is short. Accelerating scan work does not address the demonstrated queue; test isolation, scheduling, or multi-cluster capacity instead.

**Verification:** Compare identical results, execution and end-to-end latency distributions, accelerated scan metrics, warehouse usage, and QAS credits under similar concurrency. Keep QAS only if the observed workload benefit justifies the combined cost.

> **Senior insight:** Eligibility tells you what *might* accelerate; only a representative experiment shows whether it is worth paying for.

## 5. Dynamic Tables

Dynamic tables express a query result and target freshness lag; Snowflake manages refresh behavior for supported query patterns. They can simplify table-shaped transformation pipelines, but a target lag is not a promise that every refresh completes at that exact latency under all conditions.

Hidden costs and risks include:

- frequent refresh work for a target lag tighter than consumer needs
- chained dependencies where upstream lag affects downstream freshness
- refresh failures, target lag changes, and query eligibility restrictions
- compute isolation and attribution across multiple dynamic tables

Inspect refresh history, actual lag, refresh mode, dependency graph, query cost, and business SLA. Compare with scheduled tasks, streams, dbt, and full rebuilds where appropriate.

**Example:** A fraud operations table may justify a tight freshness target; a monthly finance rollup read once each morning may be better on a scheduled refresh. Do not assign both layers the same target by habit.

### Rules and limitations

- `TARGET_LAG` is a **best-effort staleness target**, not a refresh interval or a freshness guarantee. It is measured relative to pipeline root tables. Refresh duration, source changes, failures, and dependencies can cause actual lag to exceed the target.
- `TARGET_LAG = DOWNSTREAM` has no independent schedule. If no qualifying downstream dynamic table triggers it, it does not automatically refresh merely because a user queries it.
- Incremental refresh depends on supported queries and source behavior; do not assume that every transformation or refresh mode is incrementally maintained. Check the selected mode and current support before relying on its cost.
- Refreshes require compute and monitoring. Source freshness, schema changes, access, and failed or skipped refreshes still need an owner and an operational response.

**Trade-offs:** Managed refresh and a table-shaped output reduce custom orchestration, but consume storage and refresh compute and add freshness dependencies. Change detection and scheduling also use Cloud Services; billing depends on account-level usage. Tighter targets can require more frequent work without guaranteeing the SLA.

**When to use:** Fraud analysts need a repeatedly consumed transformed table within a measured freshness objective, and its SQL and sources support the chosen refresh mode. Set a target based on that objective and alert when actual lag exceeds it.

**When not to use:** The same team also produces a finance rollup once each morning after an upstream close. A short continuous target adds refresh work without a consumer benefit; a scheduled transformation after the close may provide a clearer contract.

**Verification:** Check output against source-of-truth queries, refresh history and failures, actual lag at consumption time, and refresh compute and storage costs. Test an upstream delay and verify that the consumer detects stale data.

### What triggers a refresh?

| Trigger | What happens |
| --- | --- |
| Creation | `INITIALIZE = ON_CREATE` runs the initial refresh at creation time; `ON_SCHEDULE` defers initialization. The first refresh populates the result even when subsequent refreshes are incremental. |
| Snowflake scheduler | With a time-based `TARGET_LAG`, Snowflake chooses when to check inputs and schedule work. A commit to a source table makes changes eligible for the next refresh; it does not fire a refresh per row or per transaction. If no upstream data changed, Snowflake can skip warehouse refresh work. |
| Downstream demand | `TARGET_LAG = DOWNSTREAM` has no timer of its own. A scheduled refresh of a dependent dynamic table can pull in the upstream table as needed. A `SELECT` from the upstream table is not a trigger. |
| Explicit command | `ALTER DYNAMIC TABLE <name> REFRESH` requests a one-off refresh. Use it for testing or recovery, or from an external orchestrator when that orchestrator owns the schedule. |

`TARGET_LAG = '10 minutes'` asks Snowflake to aim for data no more than ten minutes behind the pipeline's root inputs. It does not mean "run at :00, :10, :20." If a refresh is still running, Snowflake does not start a second concurrent refresh of that same table. Monitor actual lag and do not confuse it with event-time freshness: a delayed source feed can still supply old events to an otherwise healthy pipeline.

### Choosing `REFRESH_MODE`

`TARGET_LAG` sets the freshness objective; `REFRESH_MODE` determines how Snowflake computes the refreshed result. The initial refresh populates the table even when later refreshes use changes since the previous refresh.

| Mode | How it works | When to use it |
| --- | --- | --- |
| `INCREMENTAL` | Processes changes and their effect on the existing result. Explicitly requesting this mode fails at creation if the definition cannot be refreshed incrementally. | The SQL is eligible and a small part of the input typically changes between refreshes. |
| `FULL` | Re-executes the full definition on each actual refresh and replaces the result. | Most source data changes between refreshes, or a construct such as `EXCEPT` is supported only in full refresh. |
| `ADAPTIVE` | Normally refreshes incrementally. Snowflake can reinitialize the table if its heuristics judge that rebuilding is cheaper, then return to incremental refresh. The definition still needs to support incremental refresh. | Most changes are small, but occasional bulk updates or source reloads can make incremental work expensive. |
| `AUTO` | Resolves once at creation. For a new table defined with `AS SELECT`, current Snowflake behavior is to choose `ADAPTIVE` or `FULL`. Older tables that resolved to `INCREMENTAL` retain that mode. | Explore a definition, then verify the resolved mode. In production, set the intended mode explicitly so a new deployment does not silently select full refresh. |
| `CUSTOM_INCREMENTAL` | Applies user-defined `MERGE` or `INSERT` logic in `REFRESH USING` instead of maintaining an `AS SELECT` result. | Standard refresh modes cannot express the required update logic and the team can own its correctness. |

`AUTO` does not choose a different mode on each run; `ADAPTIVE` is the mode that can reinitialize when the workload changes. Check the actual mode and the reason Snowflake reports after creation:

```sql
SHOW DYNAMIC TABLES LIKE 'DT_DAILY_REVENUE'
  ->> SELECT "name", "refresh_mode", "refresh_mode_reason" FROM $1;
```

Use refresh history to compare typical and bulk-load runs. For `ADAPTIVE`, look for `REFRESH_ACTION = 'REINITIALIZE'` and `REINIT_REASON`. Before changing an existing table's mode, check whether the transition will reinitialize it.

### How incremental refresh handles joins

For a supported `INNER JOIN`, Snowflake tracks changes on **both** inputs and joins changes from each side with the matching data on the other side. With `orders JOIN customers ON customer_id`, a new order can match an existing customer, and a change to a customer's region can change the result for that customer's existing orders even if `orders` did not change.

Incremental does not mean "read only new rows." A small change on one side can touch many matches on the other. Outer joins also need to track absence of matches: with `LEFT JOIN`, inserting the first matching customer can replace a previously NULL-extended result; removing the last match can restore it. Check the [supported queries matrix](https://docs.snowflake.com/en/user-guide/dynamic-tables/supported-queries) for the exact join form. Benchmark changes on both sides; a lookup table updated in bulk can make incremental work more expensive than expected.

### Dependency chains and scheduler controls

For direct dependencies such as `RAW_ORDERS → DT_ORDER_LINES → DT_ENRICHED_ORDERS → DT_DAILY_REVENUE`, Snowflake coordinates refreshes in dependency order. A refresh reads a consistent point-in-time snapshot of its inputs, including the other side of a join. An upstream failure blocks dependent refreshes rather than publishing a partially refreshed result; the downstream table keeps its last successful data. Check refresh history for `UPSTREAM_FAILED` before retrying downstream.

- Set a time-based lag on the consumer-facing dynamic table and use `DOWNSTREAM` for intermediate tables that do not need independent refresh. If both sides of a direct dependency use time-based targets, the downstream target cannot be tighter than its upstream target. If every table in the chain uses `DOWNSTREAM`, there is no automatic trigger.
- `SUSPEND` pauses scheduled refreshes temporarily, preserves the configuration, and also suspends directly or transitively dependent dynamic tables in the same pipeline. The last result stays queryable. `RESUME` restarts scheduling; downstream tables suspended only by the cascade resume with their upstream.
- `SET SCHEDULER = DISABLE` removes the table from automatic scheduling and stops manual-refresh cascades through it. Use this when an external orchestrator owns refresh order or you want a static snapshot. Re-enable with `SET SCHEDULER = ENABLE TARGET_LAG = '<interval>'`. If the requirement is an exact business-time schedule rather than a freshness target, use a Task or an external orchestrator to request refresh explicitly.

### Worked example: orders, customer regions, and daily revenue

In a disposable schema, assume `raw_orders(order_id, customer_id, order_date, amount)`, `dim_customers(customer_id, region)` with one row per customer, and an existing `transform_wh` that the creating role can use. The rollup deliberately uses **current** customer region for historical orders; a historical-region requirement needs a different join and data model.

```sql
CREATE DYNAMIC TABLE dt_order_lines
    TARGET_LAG = DOWNSTREAM
    WAREHOUSE = transform_wh
    REFRESH_MODE = INCREMENTAL
AS
SELECT order_id, customer_id, order_date, amount
FROM raw_orders;

CREATE DYNAMIC TABLE dt_enriched_orders
    TARGET_LAG = DOWNSTREAM
    WAREHOUSE = transform_wh
    REFRESH_MODE = INCREMENTAL
AS
SELECT o.order_id, o.order_date, o.amount, c.region
FROM dt_order_lines AS o
JOIN dim_customers AS c ON o.customer_id = c.customer_id;

CREATE DYNAMIC TABLE dt_daily_revenue
    TARGET_LAG = '10 minutes'
    WAREHOUSE = transform_wh
    REFRESH_MODE = INCREMENTAL
AS
SELECT order_date, region, SUM(amount) AS revenue
FROM dt_enriched_orders
GROUP BY order_date, region;
```

Test with one order for `100` in `WEST` and no other orders for its date. After the initial refresh, the rollup should show `WEST = 100`. Change that customer's region to `EAST` in `dim_customers`, leaving `raw_orders` unchanged. After the next successful coordinated refresh, the `WEST` row should disappear and `EAST` should show `100`. To test immediately rather than wait for the scheduler, run `ALTER DYNAMIC TABLE dt_daily_revenue REFRESH` with a role authorized to refresh the relevant tables.

```sql
SELECT order_date, region, revenue
FROM dt_daily_revenue
ORDER BY order_date, region;

SELECT name, state, refresh_trigger, refresh_action, data_timestamp
FROM TABLE(INFORMATION_SCHEMA.DYNAMIC_TABLE_REFRESH_HISTORY(
    NAME => 'DT_DAILY_REVENUE'
))
ORDER BY refresh_start_time DESC
LIMIT 10;
```

Use refresh history for the upstream tables as well to distinguish source changes, skipped work, and failures. Compare this result with a direct join and aggregation on the source tables. Drop the test dynamic tables in reverse dependency order when finished so they stop consuming refresh compute.

> **Architecture insight:** Set freshness from the consumer's decision deadline and operate for missed targets, rather than treating a target lag as an SLA guarantee.

## 6. Warehouse Size, Multi-Cluster, And Scaling Policy

- **Resize up** when one query's execution is compute/memory constrained after avoidable work is addressed.
- **Multi-cluster or scale out** when concurrent queries queue for capacity and the workload is eligible for that behavior.
- **Separate warehouses** when workload classes need independent concurrency, access, schedule, or cost ownership.
- **Auto-suspend/resume and scaling policy** control idle usage, resume latency, queue behavior, and cost.

A larger single warehouse and additional clusters solve different problems. Benchmark one representative workload and concurrency profile. Track credits/usage and effects on neighboring workloads before rollout.

**Example:** A query with high execution time and remote spill but little queueing is a candidate for SQL/data-shape investigation and a controlled size test. Many short queries with high overload queueing point instead toward workload isolation, scheduling, or eligible multi-cluster behavior.

### Rules and limitations

| Control | Rule and limitation | Trade-off |
| --- | --- | --- |
| Resize | Test a larger size for an execution-bound query after reducing avoidable scan, join fan-out, and spill. More resources do not guarantee a proportional speedup. | Higher credit rate; a shorter run can still cost more or less overall. |
| Multi-cluster | Additional clusters primarily increase **concurrency**, not the resources assigned to one slow query. Check edition and warehouse eligibility. | Lower overload queueing can require more active clusters and credits. |
| Separate warehouses | Route workload classes explicitly when they need isolation or independent ownership. Shared data does not require shared compute. | Clearer cost and concurrency boundaries, but separate idle time and duplicated warm-up/cache. |
| Scaling policy | In auto-scale mode, compare Standard and Economy for the workload's queue tolerance and cost. It controls cluster scaling, not warehouse size. | Starting capacity sooner can improve latency; conserving clusters can leave queries queued longer. |
| Auto-suspend/resume | Choose an idle interval from arrival patterns and latency needs. Suspending clears the warehouse local cache; resuming adds startup latency. | Shorter idle periods save compute but can increase cold-start and cache-warmup costs. |

**Resize — use:** A nightly query still spills remotely after fixing its join grain. Test the same query on two sizes. **Do not use:** Its dominant delay is overload queueing from many users; test concurrency controls instead. **Verify:** Compare results, execution time, spill, and total credits, not only the credit rate.

**Multi-cluster — use:** Concurrent dashboards experience overload queueing at peak time. **Do not use:** One query is slow in isolation with no queueing. **Verify:** Replay a comparable concurrency profile and compare queue latency, cluster usage, and credits.

**Separate warehouses — use:** Scheduled transformations interfere with latency-sensitive dashboards; route each class to its own warehouse. **Do not use:** A small, predictable workload already meets its SLA and separate warehouses would mostly add idle time. **Verify:** Compare each workload's latency, queueing, and combined credits, including both warehouses' idle and warm-up periods.

**Scaling policy — use:** An auto-scale warehouse experiences repeatable peaks; compare Standard and Economy against its queue-latency objective. **Do not use:** One query is slow without concurrent demand; changing cluster start behavior will not fix its execution plan. **Verify:** Compare peak queue-time distribution, active-cluster time, and credits over similar traffic.

**Auto-suspend/resume — use:** An intermittent development workload can tolerate startup latency, so test a short idle timeout. **Do not use:** Apply that timeout blindly to a dashboard receiving frequent bursts with a tight latency objective. **Verify:** Compare end-to-end cold and warm latency, warehouse idle usage, and cache behavior across the actual arrival pattern.

**When to use:** A BI warehouse has many concurrent short dashboard queries and significant *overload* queueing at peak time. Test auto-scale multi-cluster or isolate scheduled reports from interactive queries; compare queue time and total credits during the same peak period.

**When not to use:** A single nightly query has almost no queue time but a large join fan-out and remote spill. Adding clusters does not distribute that individual query across them; fix the join grain first, then test a larger warehouse if execution remains resource-bound.

**Verification:** Keep the query mix and concurrency comparable; check correctness, p50/p95 queue and execution times, spill, warehouse and cluster usage, and effects on neighboring workloads. Distinguish provisioning queue time from overload queue time and include resume/cache state in the report.

> **Senior insight:** Scale **up** to test a per-query resource constraint; scale **out** to test a concurrency constraint. Neither replaces a correct query plan.

## 7. Pre-Aggregated Or Materialized Data Products

A curated aggregate table can reduce repeated scans and joins for stable dashboard or reporting workloads. It adds a refresh pipeline, storage, lineage, quality checks, and freshness contract. It may be preferable to an automatic feature when the team needs explicit modeling and release control; it may be unnecessary when workload volume is small.

Define grain, source-of-truth ownership, refresh semantics, late-data handling, and consumers before building it.

**Example:** If five dashboards repeatedly join orders and items to report daily revenue by region, a tested `(order_date, region)` aggregate may reduce repeated work. If only one low-volume query uses it, query-time computation is likely simpler.

### Rules and limitations

- Define the grain, measures, dimensions, and source of truth before writing the pipeline. Document whether cancelled orders, refunds, and late-arriving records change past periods.
- Unlike an MV, an explicitly maintained table can implement broader joins and correction logic, but the team owns refresh scheduling, idempotency, backfill, failure recovery, tests, and access controls.
- Do not aggregate away dimensions or detail that consumers need, and do not assume every measure is additive. For example, distinct customer counts cannot generally be summed across regions when customers occur in more than one region.
- A refresh must publish a consistent result and expose its freshness to consumers. Define what readers see during failure and how an operator repairs a missed or partial run.

**Trade-offs:** Shared, tested output can remove repeated joins and aggregation and provide a stable contract. In exchange, the platform stores another copy, pays for refresh, and assumes responsibility for correctness, lineage, and recovery.

**When to use:** Five dashboards calculate the same daily revenue by region from orders and items. A tested aggregate with the same join and business rules can serve all five, provided a daily freshness contract meets their needs.

**When not to use:** One analyst runs the same calculation occasionally, needs transaction-level drill-down, or requires dimensions excluded from the aggregate. Keep the detail query or revise the contract rather than serving an incomplete result.

**Verification:** Reconcile aggregate rows against the source query at the declared grain, including refunds and late records; test reruns and backfills for duplicates or omissions. Compare dashboard latency and total refresh, storage, and operational costs against query-time computation.

> **Architecture insight:** A pre-aggregate is a data product with a grain, freshness contract, and correction owner—not just a faster table.

## 8. Feature Cost Ledger

| Feature/change | Direct cost | Less-visible cost | Evidence to keep it |
| --- | --- | --- | --- |
| Clustering | Automatic-clustering compute and storage effects | Maintenance churn, DML interaction, ownership | Sustained query savings for recurring predicates |
| Search Optimization | Service storage and maintenance | Configuration drift, eligibility limits | Better latency/cost for measured selective lookups |
| Materialized view | Stored data and maintenance | Refresh load, edition/definition restrictions | Repeated query reduction greater than maintenance cost |
| Query Acceleration | Serverless acceleration usage | Feature eligibility and attribution complexity | Improvement in the intended query group with acceptable usage |
| Dynamic table | Stored data and refresh compute; possible Cloud Services charges | Cascaded lag, refresh retries, monitoring burden | Business-aligned freshness at acceptable refresh cost |
| Larger warehouse | Higher compute rate | Idle spend and competition with other workloads | Lower SLA miss rate or total runtime with controlled cost |
| Multi-cluster | Additional active cluster usage | Scaling policy behavior and cost variability | Lower concurrency queueing for the target workload |
| Aggregate table | Storage and scheduled/incremental refresh | Duplicate logic, lineage, freshness and correction paths | Reused result materially reduces total workload cost |

```mermaid
flowchart LR
    subgraph SL["Serverless credits"]
        AC["Automatic clustering"]
        SOM["Search Optimization maintenance"]
        MVM["Materialized view maintenance"]
        QAU["Query Acceleration"]
    end
    subgraph WC["Warehouse credits"]
        LW["Larger warehouse"]
        MCL["Extra clusters"]
        DTR["Dynamic table refresh"]
        AGR["Aggregate table refresh"]
    end
    subgraph ST["Storage"]
        SOS["Search access paths"]
        MVS["Materialized view data"]
        DTS["Dynamic table data"]
        AGS["Aggregate table data"]
    end
```

Serverless usage is billed separately from warehouse compute, so attribute both when judging whether a feature pays for itself. Clustering can also increase retained storage when it rewrites data.

```mermaid
quadrantChart
    title Qualitative positioning only - not measured data
    x-axis Low ongoing cost --> High ongoing cost
    y-axis Low query benefit --> High query benefit
    quadrant-1 Keep if savings exceed cost
    quadrant-2 Prefer first
    quadrant-3 Low stakes
    quadrant-4 Retune or remove
    SQL fix for fan out: [0.1, 0.85]
    Clustering matched predicate: [0.62, 0.75]
    Clustering by size alone: [0.65, 0.15]
    SOS selective lookup: [0.56, 0.82]
    SOS on range scan: [0.58, 0.1]
    MV repeated dashboard: [0.68, 0.65]
    QAS eligible scan: [0.4, 0.62]
    Five minute lag monthly rollup: [0.85, 0.12]
    Bigger warehouse for queue: [0.75, 0.25]
    Multi cluster for queue: [0.7, 0.72]
```

The same feature lands in different quadrants depending on workload fit; the casebook shows the mismatched versions.

## Removal And Re-Evaluation

Every optimization should have an owner, baseline, success measure, cost measure, and re-evaluation trigger. Remove or retune it when the workload, data distribution, service objective, edition, or account capability changes.

```mermaid
flowchart LR
    B["Baseline workload<br/>and cost"] --> E["Enable feature<br/>with owner"]
    E --> M["Measure benefit<br/>and feature usage"]
    M --> K{"Benefit exceeds cost?"}
    K -->|"Yes"| T["Keep and watch triggers"]
    K -->|"No"| R["Retune or remove"]
    T -->|"Workload, data, SLA or edition change"| M
    R --> B
```

## Official References

- [Clustering keys](https://docs.snowflake.com/en/user-guide/tables-clustering-keys)
- [Search Optimization Service](https://docs.snowflake.com/en/user-guide/search-optimization-service)
- [Query Acceleration Service](https://docs.snowflake.com/en/user-guide/query-acceleration-service)
- [Materialized views](https://docs.snowflake.com/en/user-guide/views-materialized)
- [Dynamic table performance](https://docs.snowflake.com/en/user-guide/dynamic-tables-performance)
- [Dynamic table target lag](https://docs.snowflake.com/en/user-guide/dynamic-tables/target-lag)
- [Dynamic table refresh modes](https://docs.snowflake.com/en/user-guide/dynamic-tables/refresh-modes)
- [Dynamic table incremental refresh operators](https://docs.snowflake.com/en/user-guide/dynamic-tables/refresh-optimization)
- [Dynamic table pipeline consistency](https://docs.snowflake.com/en/user-guide/dynamic-tables/data-consistency)
- [Dynamic table scheduler and lifecycle controls](https://docs.snowflake.com/en/user-guide/dynamic-tables/manage)
- [Multi-cluster warehouses](https://docs.snowflake.com/en/user-guide/warehouses-multicluster)
- [Warehouse cache](https://docs.snowflake.com/en/user-guide/performance-query-warehouse-cache)
