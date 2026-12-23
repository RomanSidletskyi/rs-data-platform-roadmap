# Query Performance Diagnosis Playbook

## Purpose and scope

This guide is a practical foundation for explaining why a Snowflake query or workload is slow, choosing a corrective action, and proving that the change helped without changing the answer. It expands the metric definitions in [02 Metrics Reference](02_metrics_reference.md) into a repeatable investigation method. It also maps the same diagnostic questions to PostgreSQL, BigQuery, Amazon Redshift, and ClickHouse.

The central rule is: **locate the time, identify the operator or wait, explain its input and data shape, then test one falsifiable change.** A high metric is evidence, not a diagnosis. No universal partition, spill, skew, or latency threshold works for every query.

Prerequisites: basic SQL, joins and aggregation, and familiarity with [Query Profile](01_execution_plan_analysis.md). For feature-specific implementation, continue to [Clustering and Pruning](10_clustering_and_pruning.md), [Search Optimization](11_search_optimization.md), [SQL Patterns and Operators](04_sql_patterns_and_operators.md), and [Optimization Features and Hidden Costs](06_optimization_features_and_hidden_costs.md).

## Learning outcomes

After working through the guide, you should be able to:

- separate compilation, queueing, execution, and result delivery;
- read scan, pruning, join cardinality, skew, spill, network, and cost evidence without conflating them;
- distinguish a symptom from a likely cause and name evidence that could disprove your hypothesis;
- rewrite a query while preserving its intended grain and results;
- compare a before/after workload under controlled conditions;
- translate Snowflake's observability concepts to other database engines without assuming metric names or semantics are identical.

## The diagnostic loop

```mermaid
flowchart TD
    A["Define the symptom, consumer SLA, and expected result grain"] --> B["Capture query ID, SQL, parameters, warehouse, data and cache state"]
    B --> C{"Where is the time?"}
    C -->|"Compilation"| D["Inspect SQL and view complexity"]
    C -->|"Provisioning, repair, overload or blocking"| E["Investigate the matching wait"]
    C -->|"Execution"| F["Find the expensive operators in Query Profile"]
    C -->|"Result delivery or client"| G["Measure result size and client/network time"]
    F --> H["Inspect rows, scan, pruning, skew, spill and network"]
    D --> I["Write a falsifiable hypothesis"]
    E --> I
    G --> I
    H --> I
    I --> J["Change one variable; verify identical business results"]
    J --> K{"Latency and total cost improved?"}
    K -->|"No"| I
    K -->|"Yes"| L["Roll out with owner, monitoring and rollback trigger"]
```

### Record the comparison contract

For a single query, capture:

- query ID, exact SQL or parameterized hash, bind values and query tag;
- start time, status, user/role, warehouse name, size, cluster configuration and session settings;
- table versions/data volume, expected output grain, correctness checks and freshness requirement;
- cache state and whether persisted result reuse was possible;
- concurrent workload and the latency objective, preferably including p50 and p95 over repeated executions;
- warehouse, serverless-feature, and storage cost scope relevant to the change.

Change one factor at a time when possible. If warehouse size, SQL, data volume, cache state, and concurrency all change together, the test cannot attribute the result to one cause. A faster query that returns a different answer or grain is a regression.

## Start by locating the time

Use the query-level history fields to decide whether to investigate SQL execution at all.
The time values shown below are milliseconds in `QUERY_HISTORY`. Treat them as separately reported components and inspect the execution details; do not assume that a hand-calculated sum is a complete model of application-visible latency.

| Signal | What it tells you | First investigation |
|---|---|---|
| `TOTAL_ELAPSED_TIME` | End-to-end statement duration as recorded by Snowflake | Decompose the components below; total time alone does not identify the bottleneck. |
| `COMPILATION_TIME` | Planning and compilation time | Check complex generated SQL, deeply nested views, repeated compilation, and query shape variation. |
| `EXECUTION_TIME` | Time executing the query plan | Open Query Profile and find expensive operators. |
| `QUEUED_PROVISIONING_TIME` | Wait related to provisioning, resuming, or resizing the warehouse | Check suspend/resume policy, resize activity, and the interactive latency contract. |
| `QUEUED_REPAIR_TIME` | Wait for warehouse repair | Check whether this is an isolated platform event or recurring operational evidence. |
| `QUEUED_OVERLOAD_TIME` | Wait because the active warehouse is overloaded | Correlate with concurrency and workload classes; evaluate scheduling, isolation, or multi-cluster capacity. |
| `TRANSACTION_BLOCKED_TIME` | Time blocked by concurrent DML | Find the competing write activity and transaction pattern. |
| Result/client time | Time after Snowflake execution, including transfer and application processing | Compare result bytes/rows and client-side telemetry. Do not attribute client time to a TableScan. |

```mermaid
flowchart LR
    T["High total elapsed time"] --> Q{"Which component dominates?"}
    Q -->|"Compilation"| C["SQL and view graph"]
    Q -->|"Provisioning / repair"| P["Warehouse lifecycle or repair"]
    Q -->|"Overload queue"| O["Concurrency and workload isolation"]
    Q -->|"Transaction blocked"| B["Concurrent DML and locking pattern"]
    Q -->|"Execution"| E["Query Profile operators"]
    Q -->|"After execution"| R["Result transfer and client"]
```

**Trap:** “The query took 30 seconds, so the SQL needs rewriting.”

**Why this is insufficient:** If 27 seconds were overload queue time and execution took 3 seconds, reducing a TableScan may not materially improve the user-visible latency.

**Verification:** Compare the same query group's p50/p95 queue and execution components over a representative peak, not just one run.

## Three foundational signals: pruning, skew, and spill

These are useful starting signals, not an official or exhaustive Snowflake metric set. They describe different stages of work and can interact.

| Signal | Core question | Snowflake evidence |
|---|---|---|
| **Pruning** | Could the scan avoid reading irrelevant micro-partitions? | `TableScan` partitions scanned / total, bytes scanned, access predicates, projected columns. |
| **Data skew** | Is work distributed unevenly across keys or execution workers? | Query Profile timing/synchronization and operator evidence are indirect. Profile key frequencies and join/group cardinality in the data. Snowflake does not expose Redshift-style `data_skewness` as a standard per-step field in `GET_QUERY_OPERATOR_STATS`. |
| **Spill** | Did an operator's intermediate state exceed available in-memory/local resources and spill to disk? | `bytes_spilled_local_storage` / `bytes_spilled_remote_storage` for the responsible operator, plus its input/output rows and time breakdown. |

An inefficient scan can feed an oversized join; the join can create skewed intermediate data; the resulting join, sort, window, or aggregate can spill. Do not assume the most visible downstream symptom is the root cause.

### 1. Pruning: avoid reading what the query does not need

Snowflake stores table data in micro-partitions and maintains metadata about those partitions. During a scan, predicates can allow the engine to skip partitions that cannot contain matching values. Pruning is about **which partitions can be skipped**, not about whether the later operators are efficient.

#### How to investigate

1. Start with each `TableScan` operator, not a query-wide percentage alone.
2. Record partitions scanned and total, bytes scanned, columns read, and access/filter predicates.
3. Compare those values with what the query must return. A full historical aggregate may correctly scan most of a table.
4. Confirm predicate types, boundaries, timezone semantics, casts, and whether the queried field has useful micro-partition locality.
5. For `VARIANT`, inspect extracted paths and consider whether a stable, typed projection would improve repeated access.
6. Test a representative query after a semantics-preserving change. Only then evaluate clustering or Search Optimization.

#### Bad and better query

Assumption for this example: `order_ts` is `TIMESTAMP_NTZ` containing UTC wall-clock values, and the report needs the UTC day from midnight inclusive to the next midnight exclusive.

**Bad approach**

```sql
SELECT order_id, customer_id, amount
FROM analytics.orders
WHERE DATE_TRUNC('DAY', order_ts) = '2026-01-15 00:00:00'::TIMESTAMP_NTZ;
```

**Why it may be worse:** Applying a function to the stored column can make a predicate harder to use for pruning. Snowflake may simplify or optimize particular expressions, so the SQL shape alone does not prove that pruning failed.

**Better candidate**

```sql
SELECT order_id, customer_id, amount
FROM analytics.orders
WHERE order_ts >= '2026-01-15 00:00:00'::TIMESTAMP_NTZ
  AND order_ts <  '2026-01-16 00:00:00'::TIMESTAMP_NTZ;
```

The half-open range makes the timestamp boundaries explicit and can make pruning easier when table data is organized by time.

**Trade-offs:** A range predicate does not create locality that the table does not have. If the relevant dates are scattered through most micro-partitions, the scan can remain broad. Clustering could improve selected recurring access paths but adds maintenance cost.

**Verification:** Confirm identical rows including midnight boundaries, then compare `PARTITIONS_SCANNED`, `PARTITIONS_TOTAL`, scan bytes, and execution time from the same profile source. If the profile is unchanged, do not claim the rewrite improved pruning.

> **Senior insight:** A selective `WHERE` clause is not evidence of a selective physical scan. Verify the scan and preserve exact type and timezone semantics.

#### When a large scan is not a problem

If a query sums every order for the entire year, scanning most of that year's partitions may be the correct work. A high scanned/total ratio is only suspicious relative to expected selectivity and the actual data the consumer needs. A low ratio can also hide excessive bytes if the query reads wide columns or large semi-structured values.

### 2. Data skew: uneven work, not merely a large key value

Skew means that a distribution key sends a disproportionate amount of data or work to one partition/worker compared with others. For example, if 70% of fact rows have `customer_id = 42`, work partitioned by `customer_id` can be imbalanced. Other workers can finish early while the slowest partition determines stage completion.

The numeric magnitude of a key is irrelevant: key `999999` is not inherently skewed. The important facts are frequency, row width, downstream fan-out, and the execution's distribution strategy.

#### Snowflake evidence and limitations

Snowflake Query Profile may show time in `synchronization`, network movement, and a slow join/aggregate/window. These are **clues**, not direct per-worker skew measurements. Unlike Amazon Redshift's `SYS_QUERY_DETAIL.data_skewness` / `time_skewness` or BigQuery's average-versus-maximum worker timing, standard Snowflake operator statistics do not provide a single built-in max/average worker skew ratio.

Use data profiling to test the hypothesis:

```sql
SELECT
    customer_id,
    COUNT(*) AS row_count
FROM analytics.order_events
GROUP BY customer_id
ORDER BY row_count DESC
LIMIT 20;
```

This exact aggregation reads data and can itself be expensive on a large table. Run it on the relevant date range or a representative sample when that still answers the question; do not treat the diagnostic query as free. Profile both sides of a join: an assumed unique dimension key may have duplicates, and one hot key on the fact side may have vastly more rows than all others.

#### Bad and better query

Assumptions: the report's intended output is one row per order date and customer region; `dim_customers.customer_id` is unique; orders for unknown customers are intentionally excluded by an inner join; customer region is current region, not historical-at-order-time region.

**Bad approach**

```sql
SELECT
    c.region,
    o.order_date,
    SUM(o.amount) AS revenue,
    COUNT(*) AS order_count
FROM analytics.orders AS o
JOIN analytics.dim_customers AS c
  ON c.customer_id = o.customer_id
WHERE o.order_date >= '2026-01-01'::DATE
  AND o.order_date <  '2026-02-01'::DATE
GROUP BY c.region, o.order_date;
```

The SQL can be correct. The risk is joining every transaction row before a report that only needs daily totals. If a small number of customers account for most transactions, the join and redistribution can carry a disproportionate number of rows through the expensive stage.

**Better candidate**

```sql
WITH order_totals AS (
    SELECT
        customer_id,
        order_date,
        SUM(amount) AS revenue,
        COUNT(*) AS order_count
    FROM analytics.orders
    WHERE order_date >= '2026-01-01'::DATE
      AND order_date <  '2026-02-01'::DATE
    GROUP BY customer_id, order_date
)
SELECT
    c.region,
    o.order_date,
    SUM(o.revenue) AS revenue,
    SUM(o.order_count) AS order_count
FROM order_totals AS o
JOIN analytics.dim_customers AS c
  ON c.customer_id = o.customer_id
GROUP BY c.region, o.order_date;
```

This is equivalent only under the stated grain, join, and dimension assumptions. It reduces rows crossing the join when each customer has many orders per day; a very hot customer becomes one row per date before the join. This can move work into the upstream aggregate rather than eliminate all skew, and the region-level aggregate still must process that customer's contribution. Snowflake may already optimize the original query, so measure rather than assume.

**Other techniques, chosen by evidence**

- Fix duplicate dimension keys or incomplete join predicates when they violate the data contract; do not silently deduplicate valid multi-match relationships.
- Filter and project columns before expensive operators where that preserves semantics.
- Pre-aggregate at a useful grain before joining if downstream consumers do not need detail.
- Separate a known heavy-hitter key from the ordinary path only when it materially changes execution and both branches have clear, disjoint semantics.
- Do not apply salting as a generic Snowflake fix. It adds complexity and may not control Snowflake's internal redistribution; use it only when the engine exposes a suitable distribution mechanism and the full result can be recombined correctly.

**Trade-offs:** Pre-aggregation can reduce join input and spill, but it can lose detail required downstream, alter distinct/non-additive metrics, or change slowly changing dimension semantics. A hot-key special case adds query complexity and must be revisited as distributions change.

**Verification:** Check the expected result grain and totals, dimension-key uniqueness, input/output rows at the join and aggregate, execution-time breakdown, network and spill on the affected nodes, and representative query latency. Snowflake synchronization time by itself does not prove skew.

> **Senior insight:** Diagnose skew from an uneven distribution of work, then reduce or rebalance that work without changing the business grain.

### 3. Spill: large intermediate state

Join, sort, window, and aggregation operators may need intermediate state. When the working state exceeds available resources, Snowflake can spill to local storage and, when necessary, remote storage. Remote spill often adds substantial I/O latency, but neither local nor remote spill by itself proves that a warehouse resize is the right fix.

#### Bad and better query

Assumptions: the report needs January revenue by region, using `order_items.line_amount` as the revenue measure; `dim_customers.customer_id` is unique; the customer region is the current region.

**Bad approach**

```sql
SELECT
    c.region,
    DATE_TRUNC('MONTH', o.order_ts) AS order_month,
    SUM(i.line_amount) AS revenue
FROM analytics.orders AS o
JOIN analytics.order_items AS i
  ON i.order_id = o.order_id
JOIN analytics.dim_customers AS c
  ON c.customer_id = o.customer_id
WHERE o.order_ts >= '2026-01-01'::TIMESTAMP_NTZ
  AND o.order_ts <  '2026-02-01'::TIMESTAMP_NTZ
GROUP BY c.region, DATE_TRUNC('MONTH', o.order_ts)
ORDER BY c.region, order_month;
```

This is a valid query for the stated report, but it sends every matching item row through the customer join before the monthly aggregate. If many items collapse to a small number of customer/month groups, the join and downstream aggregate can receive a much larger intermediate rowset.

**Better candidate**

```sql
WITH order_totals AS (
    SELECT
        o.customer_id,
        DATE_TRUNC('MONTH', o.order_ts) AS order_month,
        SUM(i.line_amount) AS revenue
    FROM analytics.orders AS o
    JOIN analytics.order_items AS i
      ON i.order_id = o.order_id
    WHERE o.order_ts >= '2026-01-01'::TIMESTAMP_NTZ
      AND o.order_ts <  '2026-02-01'::TIMESTAMP_NTZ
    GROUP BY o.customer_id, DATE_TRUNC('MONTH', o.order_ts)
)
SELECT
    c.region,
    o.order_month,
    SUM(o.revenue) AS revenue
FROM order_totals AS o
JOIN analytics.dim_customers AS c
  ON c.customer_id = o.customer_id
GROUP BY c.region, o.order_month
ORDER BY c.region, o.order_month;
```

The candidate aggregates item measures to customer/month before joining the dimension, reducing the rows entering the customer join when customers have many items. Under the stated unique-key and current-region assumptions, it returns the same region/month revenue. If the report needs item/SKU detail, this pre-aggregation is too early; retain the detail and choose another optimization.

#### Fix order

1. Identify the operator that spills and its input/output rows.
2. Check whether the operator received avoidable columns or rows.
3. Check join multiplicity, skew, sort/window partition sizes, and grouping cardinality.
4. Reduce or pre-aggregate only when correctness and output grain are preserved.
5. If the remaining required operation is still resource-bound, test a larger warehouse as a controlled experiment.

**Trade-offs:** Reducing intermediate state often improves both spill and network movement. A larger warehouse can provide more resources but raises compute rate and can leave an avoidable join explosion intact.

**Verification:** Compare correct totals and row grain, spill bytes per operator, operator execution time, scan/network metrics, query latency, and warehouse cost. Keep the change only if the expected metrics move and the result remains equivalent.

> **Senior insight:** Treat spill as a location where a plan paid extra I/O; trace backwards to why that operator needed so much intermediate state.

## Other important Snowflake metric families

### Rows and cardinality

At every important Filter, Join, Flatten, Aggregate, Window, and Sort, compare input/output rows and the intended grain.

- A selective filter should reduce rows if the data actually matches that expectation.
- A join that greatly increases rows can be valid many-to-many fan-out or an accidental duplicate/missing-key problem.
- `FLATTEN` intentionally changes grain; count children per parent and ensure parent-level measures are not summed repeatedly.
- A high number of rows entering a sort/window can explain downstream work even when the final result has few rows.

**Do not conflate fan-out with skew:** fan-out is a cardinality/output problem. Skew is an uneven distribution of work. One can cause the other, but either can occur without the other.

### Bytes read, columns, and cache

`BYTES_SCANNED` and per-operator scan bytes help distinguish a large physical read from a large output. A query that returns 100 rows can still scan terabytes. Narrow projection to required columns and confirm the result contract.

`PERCENTAGE_SCANNED_FROM_CACHE` is the fraction of scanned data read from warehouse local cache (represented 0–1 in Query History). It does not say what fraction of the table was scanned, and it is not proof of an efficient query. `USE_CACHED_RESULT = FALSE` disables persisted-result reuse, not local warehouse cache. Keep cold and warm execution comparisons separate; see [Caching](05_caching.md).

### Network movement

Inspect `BYTES_SENT_OVER_THE_NETWORK`, operator `network_bytes`, and `network_communication` time. They can point to redistribution for joins or aggregates, large intermediate rowsets, or external/cross-region paths. They do not identify which of these causes applies by themselves.

Investigate the associated operator and its input rows. Check join/aggregate grain, duplicate keys, unnecessary columns, and where large intermediates are created. A distributed join may need data movement; the goal is not zero network but justified movement at acceptable latency and cost.

### Result and client delivery

`BYTES_WRITTEN_TO_RESULT` and rows returned describe the result burden. If warehouse execution is short but the application is slow, measure fetch time, client deserialization, network transfer, and downstream rendering. Returning fewer rows or columns can help only if it preserves the consumer contract.

### Cost and workload percentiles

Use grouped query history (parameterized query hash) or equivalent workload reports for p50/p95 and volume. A single fast execution does not establish improved user experience. Compare a representative time window with similar traffic and data conditions.

`QUERY_ATTRIBUTION_HISTORY.CREDITS_ATTRIBUTED_COMPUTE` estimates warehouse compute attributed to a query; it excludes warehouse idle time and other costs such as storage, data transfer, Cloud Services, and serverless features. `CREDITS_USED_QUERY_ACCELERATION` is reported separately for QAS. Account Usage data has latency. For a change that creates or maintains a feature, include the corresponding service and storage usage plus warehouse metering; see [Attributing Snowflake cost](https://docs.snowflake.com/en/user-guide/cost-attributing).

**Trade-off:** Query attribution is useful for comparing query execution, but it is not a complete bill. Warehouse-level metering captures shared and idle compute better, but is harder to assign to one query. Use both at matching workload/time scopes.

Example attribution query (replace the tag and time window; query tags should be set consistently by the application):

```sql
SELECT
    query_tag,
    warehouse_name,
    COUNT(*) AS attributed_queries,
    SUM(credits_attributed_compute) AS warehouse_compute_credits,
    SUM(COALESCE(credits_used_query_acceleration, 0)) AS qas_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
WHERE start_time >= DATEADD('DAY', -7, CURRENT_TIMESTAMP())
  AND query_tag = 'orders_dashboard'
GROUP BY query_tag, warehouse_name
ORDER BY warehouse_compute_credits DESC;
```

This is a workload attribution sample, not a complete-cost query: the view has ingestion latency; very short queries (about 100 ms or less) are not attributed; idle warehouse, storage, transfer, Cloud Services, and other serverless costs require other usage sources. A query-level optimization can reduce attributed execution cost while the warehouse's total cost stays flat because of idle time or other workloads.

## Diagnostic case cards: avoid fixing the wrong layer

These are deliberately short decision examples. They complement the detailed pruning, skew, and spill examples above.

### Time and queueing

**Symptom:** an interactive query's elapsed time increased during the morning peak.

**Bad response:** resize the warehouse immediately because the query is "slow."

**Why bad:** if `QUEUED_OVERLOAD_TIME` dominates and execution is normal, resizing can raise the compute rate without addressing the actual workload mix. If provisioning dominates, changing the SQL scan is similarly unrelated.

**Good response:** compare provisioning, repair, overload, transaction-blocked, compilation, and execution time for the affected query group. Correlate overload with concurrent workloads. Test workload isolation or a multi-cluster policy for overload; adjust resume behavior only when provisioning is the demonstrated issue; tune SQL only when execution dominates.

**Trade-offs:** workload isolation can reduce contention but may add warehouses and idle spend. Multi-cluster can reduce concurrency waits but can increase credits. A longer-running warehouse can avoid startup latency but consumes compute while idle.

**Verification:** compare peak p95 elapsed and queue components, execution time, cluster/warehouse metering, and neighboring workloads over comparable windows. Include cold starts if users experience them.

### Bytes read, projection, and cache

Assumption: the application uses only `order_id`, `order_date`, and `amount`.

**Bad approach**

```sql
SELECT *
FROM analytics.orders
WHERE order_date >= '2026-01-01'::DATE
  AND order_date <  '2026-01-08'::DATE;
```

**Better candidate**

```sql
SELECT order_id, order_date, amount
FROM analytics.orders
WHERE order_date >= '2026-01-01'::DATE
  AND order_date <  '2026-01-08'::DATE;
```

Both return the same rows, but the narrow projection matches the consumer contract and avoids carrying unused fields. Do not claim fewer partitions unless the profile shows it; projection may reduce bytes without changing partition pruning.

**Trap:** comparing a high-cache repeat with a cold baseline. `PERCENTAGE_SCANNED_FROM_CACHE` tells where scanned bytes were read from, not how much of the table was scanned. Disable persisted-result reuse when measuring execution (`USE_CACHED_RESULT = FALSE`), but separately control local-cache state; this session setting does not clear it.

**Verification:** compare output columns/rows, scan bytes, partitions, cache percentage, result bytes, cold/warm latency, and cost. See [Caching](05_caching.md) for controlled cache tests.

### Join fan-out and network

**Symptom:** a Join emits far more rows than expected and network bytes, aggregate time, or spill rise.

**Bad response:** call every output/input ratio above one "skew" and add compute.

**Why bad:** a one-to-many join can legitimately increase rows. Fan-out concerns output cardinality and the intended grain; skew concerns an uneven distribution of work. More compute can make an incorrect many-to-many result more expensive.

**Good response:** state the grain before the join, check key uniqueness and multiplicity on each side, and inspect Join input/output rows. If a dimension should be unique but is not, fix or quarantine the source-contract violation. If many-to-many output is valid, measure its actual downstream cost. Pre-aggregate only measures that are additive and only to a grain that preserves the report.

**Trade-offs:** fixing an invalid key relation restores correctness and often reduces work, but requires a survivorship/data-quality rule. Pre-aggregation reduces rows and network movement, but can discard detail or break distinct/non-additive metrics.

**Verification:** reconcile output grain and business totals; compare Join rows, network bytes, spill, and aggregate input before/after. Validate unmatched-key and duplicate-key behavior.

### Cost: a faster query is not necessarily a cheaper workload

**Trap:** keeping a feature because one best-case query run got faster.

**Bad approach:** compare one warm query before with one cold query after, or look only at `CREDITS_ATTRIBUTED_COMPUTE` and call it the bill.

**Good approach:** group equivalent executions, compare p50/p95 and throughput under similar load, then account for query compute, idle warehouse usage, serverless feature usage, storage, and refresh/maintenance. Use one cost owner and explicit workload tags where the architecture allows it.

**Trade-offs:** precise attribution for every query is not always available or immediate; platform-level usage includes shared and idle resources but may not isolate one query. Report the scope and limitations instead of claiming false precision.

**Verification:** retain the same result/correctness contract, compare the full relevant cost scope for a representative period, and remove or retune the optimization if its recurring cost exceeds its workload benefit.

## More diagnostic patterns

| Evidence combination | Plausible direction | What to check before deciding |
|---|---|---|
| High elapsed, high overload queue, ordinary execution | Concurrency/capacity contention | Peak workload classes, warehouse load, and whether isolation or multi-cluster is appropriate. |
| High elapsed, high provisioning queue | Resume/resize/startup policy | Whether cold-start latency is expected and whether the SLA includes it. |
| High compilation, low execution | Complex or generated SQL/view graph, or frequent distinct query shapes | Query text/hash variation and view expansion; do not resize compute for compilation. |
| Selective query scans most partitions | Predicate/data locality or scan-layout issue | Type-correct predicate, actual selectivity, columns, and profile evidence before clustering/SOS. |
| Low partitions scanned, high bytes | Wide or large columns, semi-structured values, or external access | Which columns and bytes the scan reads; partition count alone is not enough. |
| Join output far exceeds intended grain | Incomplete predicate, duplicate keys, or legitimate fan-out | Key multiplicity and business grain before deduplication. |
| One key dominates data; sync time and spill rise | Possible skew amplified at join/grouping | Profile top-key distribution and operator evidence; synchronization alone is not conclusive. |
| High spill on sort/window | Wide rows or large partitions/sorts | Required ordering, partition keys, row width, and whether fewer rows can enter. |
| High external bytes/file-listing time | File layout or remote metadata/data path | File counts/sizes, external-table metadata, region and format. |
| High cache percentage on a fast run | Warm local reads | Whether user traffic is warm; report cold and warm behavior separately. |
| Small result, slow application | Result transfer or client work | Result bytes, fetch/deserialize time, and client telemetry. |

## Worked investigation: a daily revenue report

### Requirement and baseline

The report must return one row per region for the illustrative UTC date `2026-01-14`, include only completed orders with a valid customer dimension record, and meet a p95 latency target. The source has one order row per `order_id`; the dimension contract is one current row per `customer_id`. The following metrics are synthetic and illustrative, not a benchmark claim.

The baseline query joins every completed transaction row to a dimension before aggregating to region. Query Profile shows a broad TableScan, a large row volume entering the Aggregate, remote spill on that operator, and high execution time. Query History shows little queue time. The dimension is assumed unique, so the join is not declared erroneous merely because many fact rows pass through it.

```sql
-- Illustrative baseline; one row per region for the fixed UTC day.
SELECT
    c.region,
    SUM(o.amount) AS revenue,
    COUNT(*) AS order_count
FROM analytics.orders AS o
JOIN analytics.dim_customers AS c
  ON c.customer_id = o.customer_id
WHERE TO_DATE(o.order_ts) = '2026-01-14'::DATE
  AND o.order_status = 'COMPLETED'
GROUP BY c.region;
```

This is a valid query for the stated output under the dimension uniqueness assumption. It is a deliberately plausible baseline for investigation, not proof that `TO_DATE` blocks pruning or that the optimizer cannot improve the join.

### Diagnose, then rewrite

1. **Time:** verify that execution, not queueing or compilation, dominates.
2. **Pruning:** compare date filter selectivity to TableScan partitions and bytes.
3. **Join cardinality:** compare input/output rows; inspect whether `customer_id` is unique in the dimension.
4. **Skew:** check top order counts per customer for the target day. Profile indicates whether a hot key correlates with slow join/aggregate work; it does not prove it alone.
5. **Spill/network:** attribute remote spill and network bytes to the actual operators.
6. **Correct query contract:** one row per region/day, with order count and order revenue.

```sql
-- Candidate for the stated contract.
WITH daily_customer_orders AS (
    SELECT
        customer_id,
        SUM(amount) AS revenue,
        COUNT(*) AS order_count
    FROM analytics.orders
    WHERE order_ts >= '2026-01-14 00:00:00'::TIMESTAMP_NTZ
      AND order_ts <  '2026-01-15 00:00:00'::TIMESTAMP_NTZ
      AND order_status = 'COMPLETED'
    GROUP BY customer_id
)
SELECT
    c.region,
    SUM(o.revenue) AS revenue,
    SUM(o.order_count) AS order_count
FROM daily_customer_orders AS o
JOIN analytics.dim_customers AS c
  ON c.customer_id = o.customer_id
GROUP BY c.region;
```

The range is explicitly written as a UTC day; assume `order_ts` stores UTC wall-clock values as `TIMESTAMP_NTZ`. The customer-level aggregate reduces fact rows before the dimension join when customers have many orders. The CTE does not guarantee a physical materialization; confirm the actual operators and row counts in the profile. If the dimension has duplicate customer keys, resolve that contract first—pre-aggregation will not fix incorrect dimension multiplicity.

**Expected evidence if the hypothesis is correct:** fewer rows through the join, less intermediate state and spill, and possibly fewer partitions from the range predicate. If the TableScan metrics do not change, do not attribute scan improvement to the rewrite. The overall query may still scan the same required orders; the expected gain can be entirely downstream of the scan.

### Verify correctness and workload benefit

- Compare region/day output with a trusted source query on the same snapshot.
- Check total order count and revenue, including null dimensions and boundary timestamps.
- Verify dimension key uniqueness and the expected join exclusion policy.
- Compare query-profile input/output rows, scan partitions/bytes, spill, network, and execution time.
- Repeat for representative dates and query parameters, reporting cold/warm conditions separately.
- Compare p50/p95 of the query group and warehouse/feature costs over a comparable workload window.
- Roll back if the result changes unexpectedly, the feature cost exceeds the benefit, or the intended metrics do not improve.

## Controlled benchmark checklist

1. Save the query ID and exact baseline SQL/parameters.
2. Record result correctness and intended grain before optimizing.
3. Use comparable data, warehouse configuration, role, concurrency, and cache conditions.
4. Change one variable at a time; distinguish SQL rewrite from warehouse resize or a paid feature.
5. Compare elapsed components, operator time, rows, scan/pruning, spill, network, result bytes, and cost.
6. Repeat enough times to observe workload variation; use a query group and p50/p95 for user-facing claims.
7. State what did **not** improve. Do not present only the best run.
8. Assign an owner, monitoring signal, review date, and rollback condition.

## Interview questions and strong-answer prompts

### “What does high synchronization time prove?”

**Strong answer:** It indicates time attributed to coordination/synchronization in the operator breakdown, but it does not by itself prove data skew. I identify the operator and compare its input/output, network and spill, then inspect key-frequency distribution and workload conditions. Snowflake does not expose the same direct per-step skew ratio as Redshift, so I describe skew as a hypothesis until corroborated.

**Follow-up:** What evidence could disprove skew? A balanced key distribution, no long-tail operator behavior, and evidence that synchronization is dominated by another dependency or operator.

### “A query scans 95% of partitions. Is that bad?”

**Strong answer:** Only relative to expected selectivity. For a one-day lookup on a multi-year table it may indicate poor pruning; for a full-history aggregation it may be correct. I compare the filter, table layout, required columns and output with Query Profile before proposing clustering.

### “Remote spill is high. Do you resize?”

**Strong answer:** Not before locating the spilling operator and checking its input rows, join grain, skew, sort/window partition sizes, and projected row width. I remove avoidable state first, then run a controlled size test if the required operation remains resource-bound. I compare correctness, spill, latency, and credits.

### “How do you tell join fan-out from skew?”

**Strong answer:** Fan-out is about cardinality: output rows exceed the intended join grain because of multiplicity or a valid one-to-many relationship. Skew is about distribution: a few keys or partitions receive disproportionate work. I inspect join input/output rows and profile key multiplicity separately; a fan-out can create skew but they are not interchangeable.

### “How do you prove an optimization worked?”

**Strong answer:** I keep result semantics, data, warehouse, cache and concurrency comparable; change one factor; and predict the metric movement. I validate output and grain, inspect the relevant operator and query group, compare latency percentiles and total cost, then roll back if the effect is absent or the trade-off is unacceptable.

## Cross-database metric translation

The engines expose different levels of detail. Translate the **question**, not the metric name. A PostgreSQL buffer hit, Snowflake local-cache scan, and ClickHouse `read_bytes` do not have identical accounting semantics.

| Diagnostic question | Snowflake | PostgreSQL | BigQuery | Amazon Redshift | ClickHouse |
|---|---|---|---|---|---|
| Where did time go? | `COMPILATION_TIME`, queue fields, `EXECUTION_TIME`, profile breakdown | `EXPLAIN (ANALYZE, BUFFERS)` actual node timings; `EXPLAIN` cost is planner units, not milliseconds | Stage timing, timeline, `totalSlotMs` | `SYS_QUERY_DETAIL.duration` by step/segment plus queue/query history | `system.query_log.query_duration_ms`; use `ProfileEvents` for operation details |
| Is the estimate wrong? | Compare observed plan/output metrics; no identical EXPLAIN-estimate/actual-row pair for every operator | Estimated `rows` versus actual rows and `loops` in `EXPLAIN ANALYZE`; multiply per-loop values by loops when interpreting totals | Plan/stage rows and job statistics; inspect stage steps and output | Step input/output rows and bytes in `SYS_QUERY_DETAIL` | `EXPLAIN` pipeline and runtime `read_rows`/profile events; details depend on query log/settings |
| Did the scan read too much? | `PARTITIONS_SCANNED/TOTAL`, `BYTES_SCANNED`, TableScan columns | Scan node type, actual rows, `BUFFERS` hit/read | Stage `READ`, bytes processed, partition/cluster pruning evidence | `scan` step, `blocks_read`, `local_read_IO`, `remote_read_IO`, range-restricted scan flag | `read_rows`, `read_bytes`, selected marks/parts and profile events |
| Is work skewed? | Infer from key frequency plus operator, sync, spill, and network evidence; no standard direct worker-skew ratio in operator stats | Inspect parallel-worker behavior in plans/monitoring; no single universal skew metric | Compare stage `computeMsMax` with `computeMsAvg`, `readMsMax/Avg`, and shuffle distribution | `data_skewness` and `time_skewness` in `SYS_QUERY_DETAIL` | Inspect per-replica/parallel pipeline behavior and query profile events; no single universal skew number |
| Did work spill? | Per-operator local/remote spill bytes | `BUFFERS` temp read/written; sort/hash method and disk usage in plan | `shuffleOutputBytesSpilled` at stage level | `spilled_block_local_disk`, `spilled_block_remote_disk` | `ProfileEvents`, memory/temporary-disk profile, query log fields depending on version/configuration |
| Was data moved? | `BYTES_SENT_OVER_THE_NETWORK`, operator `network_bytes` | Plan nodes such as Gather/Motion equivalents and parallel workers; inspect plan/telemetry | `shuffleOutputBytes` between stages | `broadcast`, `distribute`, network-related steps/alerts | `NetworkSendBytes` and distributed query/replica events |
| What did the query cost? | Query attribution plus warehouse metering and separate feature/service costs | Workload/resource statistics depend on extensions and managed service | `totalSlotMs` and billing model/job bytes; slot time is not elapsed time | Query/cluster usage and WLM metrics | `query_log` resource metrics and service-level monitoring |

### PostgreSQL

Use `EXPLAIN` for the planned node tree and `EXPLAIN (ANALYZE, BUFFERS)` to execute and collect actual rows and time. Compare estimated and actual row counts at the earliest node where they diverge; downstream choices may have been made using that estimate. `rows` in PostgreSQL plans are output rows, not necessarily all rows scanned; `loops` means a node ran repeatedly. Buffer hits/reads and temp I/O help locate data access and spills. `EXPLAIN ANALYZE` executes the statement, so use care with writes and production workload.

### BigQuery

Queries are split into distributed stages and workers; shuffle exchanges data between stages. Inspect `totalSlotMs` for aggregate slot consumption (not wall-clock latency), `shuffleOutputBytes` and `shuffleOutputBytesSpilled`, and stage timing classifications. A large maximum worker time relative to the average for a stage can signal a long tail or skew; check data distribution and stage operations before concluding.

### Amazon Redshift

`SYS_QUERY_DETAIL` exposes step-, segment-, stream-, and query-level details. At the step level, examine input/output rows/bytes, blocks read, local/remote reads, spill blocks, and duration. `data_skewness` and `time_skewness` are direct indicators that distribution across the step or its execution time is unbalanced. Check the documented metric level; do not mix rows from different levels when aggregating.

### ClickHouse

`system.query_log` records query-level duration, rows/bytes read and written, result size, memory usage, and `ProfileEvents`. In ClickHouse Cloud the logs are local to nodes; a complete view may require querying replicas. Filter to `is_initial_query = 1` for top-level workload analysis so child queries are not double-counted; inspect child queries separately when tracing distributed execution.

## Interview synthesis: a concise answer framework

When asked how you optimize a slow analytical query, answer in this order:

1. **Contract:** What result grain, correctness, freshness, and latency objective must hold?
2. **Time:** Is elapsed time spent compiling, queued, executing, or delivering results?
3. **Operator:** Which node consumes the time, and what enters and leaves it?
4. **Mechanism:** Is the cost avoidable scanning, fan-out, skew, spill, network movement, required computation, or contention?
5. **Change:** What one SQL/data-layout/warehouse change tests the hypothesis, and what trade-off does it add?
6. **Proof:** Which result checks and profile, percentile, and cost metrics must move? What would make you reject or roll back the change?

This avoids slogan answers such as “add an index,” “use a bigger warehouse,” or “cluster the table” without a diagnosis.

## Official references

### Snowflake

- [Query Profile and Query History](https://docs.snowflake.com/en/user-guide/ui-snowsight-activity)
- [`GET_QUERY_OPERATOR_STATS`](https://docs.snowflake.com/en/sql-reference/functions/get_query_operator_stats)
- [`QUERY_HISTORY` Account Usage view](https://docs.snowflake.com/en/sql-reference/account-usage/query_history)
- [`QUERY_ATTRIBUTION_HISTORY` Account Usage view](https://docs.snowflake.com/en/sql-reference/account-usage/query_attribution_history)
- [Warehouse load monitoring](https://docs.snowflake.com/en/user-guide/warehouses-load-monitoring)
- [Attributing Snowflake cost](https://docs.snowflake.com/en/user-guide/cost-attributing)
- [Clustering keys and clustered tables](https://docs.snowflake.com/en/user-guide/tables-clustering-keys)
- [Search Optimization Service](https://docs.snowflake.com/en/user-guide/search-optimization-service)

### Other database engines

- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Google BigQuery: Query plan explanation](https://cloud.google.com/bigquery/docs/query-plan-explanation)
- [Amazon Redshift: SYS_QUERY_DETAIL](https://docs.aws.amazon.com/redshift/latest/dg/SYS_QUERY_DETAIL.html)
- [ClickHouse: system.query_log](https://clickhouse.com/docs/operations/system-tables/query_log)
