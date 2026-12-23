# Late Data, Corrections, and Replay Across the Ingestion Pipeline

## 1. Purpose and scope

This guide follows one difficult ingestion problem across all the layers that can affect its correctness:

```text
Source → object storage → stage → file format → COPY / Snowpipe
       → raw history → dbt models → business aggregates
```

It explains late-arriving data, late corrections, delays, event-time versus arrival-time partitioning, and safe replay. The examples use Snowflake and dbt, but the source contract applies to other processing systems too.

The [object-storage guide](01_files_in_object_storage.md) covers file publication and manifests. The [base Snowflake ingestion guide](../Snowflake_ingestion.md) is the overview of Snowflake loading options. This guide focuses on what happens when data arrives late or changes after an earlier delivery; it does not replace the detailed guides for configuring a stage, `COPY INTO`, Snowpipe, or dbt.

After reading, you should be able to:

- distinguish a late arrival from a correction to a previously delivered record;
- choose whether object paths use event date, arrival date, or both;
- preserve correction identity and source ordering in raw data;
- explain why Snowflake file-load tracking does not implement business correction semantics;
- select an explicit current-state, event-history, or targeted-replay strategy;
- explain how lateness affects dashboards, daily aggregates, alerts, and downstream models.

## 2. Terms and a running example

These timestamps represent different facts:

| Field | Meaning | Example |
| --- | --- | --- |
| `event_time` | When the business event occurred, according to the source | Order created on Dec 20 |
| `source_updated_at` | When the source last changed the record, if provided with defined semantics | Amount corrected on Dec 22 |
| `arrival_time` | When the producer or landing system received the record | Correction arrives on Dec 22 |
| `published_at` | When the producer finished publishing the object/batch | Manifest published on Dec 22 |
| `loaded_at` | When Snowflake loaded the file/record | `COPY` or Snowpipe loaded it on Dec 22 |

**Late arrival** means a record is first delivered after its business event time. **Late correction** means a previously delivered record is subsequently corrected. A correction can itself be delayed.

Example:

```text
Dec 20: order O-101 created, amount = 100, source_version = 1
Dec 22: source corrects the amount to 80, source_version = 2
Dec 22: correction reaches the landing zone
```

The correction has the same business `event_time` (Dec 20), but a later source version and arrival time. The desired current state is amount `80`, while the history may need to retain both versions.

```mermaid
sequenceDiagram
    participant SRC as Source
    participant OBJ as Object storage
    participant SF as Snowflake raw
    participant DBT as dbt models
    participant BI as Dashboard
    SRC->>OBJ: Dec 20: version 1, amount 100
    OBJ->>SF: Load initial delivery
    SF->>DBT: Build state and daily result
    DBT->>BI: Dec 20 result is provisional or final by policy
    SRC->>OBJ: Dec 22: correction version 2, amount 80
    OBJ->>SF: Load correction as a new file/delivery
    SF->>DBT: Reconcile key and affected event date
    DBT->>BI: Update current state and Dec 20 result
```

> **Senior insight:** `event_time` answers when the business event belongs; `arrival_time` answers when the pipeline could first act on it. Neither should silently stand in for the other.

## 3. Why event date and arrival date solve different problems

### 3.1 Partitioning only by event date

```text
landing/orders/event_date=2026-12-20/part-0001.jsonl.gz
```

This makes business-date-oriented reads convenient. But a correction received on Dec 22 still belongs to event date Dec 20. If the consumer scans only the current arrival prefix or assumes old event-date prefixes never change, it may never discover the correction.

Overwriting the original object is not a correction protocol. It obscures which bytes were delivered and can interact with file-load tracking differently for `COPY INTO` and Snowpipe.

### 3.2 Partitioning by arrival date and keeping event time in the data

```text
landing/orders/arrival_date=2026-12-20/batch_id=orders-001/data-0001.jsonl.gz
landing/orders/arrival_date=2026-12-22/batch_id=orders-002/data-0001.jsonl.gz
```

The correction is a new immutable delivery under its arrival date. Downstream logic reads its `event_time`, identifies the affected business key/date, and applies the correction.

This is often a clear landing-zone design because newly arrived data is easy to locate without rewriting historical prefixes. It does **not** mean that every downstream query should partition or filter only by arrival date.

### 3.3 Store both dates

Use an arrival-based object path for discoverability and keep event-time fields in the records or manifest. If event-date storage is also required for an analytical or contractual reason, keep the correction ID and publication time explicit.

| Layout | Pros | Cons | Best fit |
| --- | --- | --- | --- |
| Event date only | Directly groups business-date data | Late files target old prefixes; consumers need historical-prefix discovery and correction rules | Sources with bounded lateness and reliable backfill/reconciliation |
| Arrival date only | Easy to discover new deliveries; immutable delivery history | Business-date reports need event-time processing; one event date can span many prefixes | General landing and replay, especially with delayed corrections |
| Both, with explicit delivery identity | Supports event-date organization and arrival-time lineage | More path/metadata complexity; consumers must not scan both paths as duplicate copies | Contracts that require both access patterns and have clear correction semantics |

### Recommendation

For a general landing zone, prefer **immutable objects organized by arrival date and batch/delivery ID**, while preserving `event_time` and source ordering fields in every record. Derive business-date groupings downstream.

Choose event-date paths only when a consumer requirement justifies them and a correction/replay protocol guarantees that new objects in old prefixes are discovered and applied.

## 4. Select a correction contract before choosing a tool

The source must say what a later record means. These payloads are not interchangeable:

### 4.1 Immutable business events

Each record is a distinct event, such as `OrderCreated` or `PaymentCaptured`. A late record adds a missing event; it does not replace a prior event. Consumers preserve the event history and apply business rules over it.

Required identity is usually an event ID plus source ordering/sequence information where needed.

### 4.2 Replacement state

Each record describes the latest known state of an entity:

```json
{
  "order_id": "O-101",
  "source_version": 2,
  "event_time": "2026-12-20T14:30:00Z",
  "source_updated_at": "2026-12-22T08:30:00Z",
  "amount": 80
}
```

The consumer selects the greatest valid source version per key. `arrival_time` is useful lineage but is not automatically a valid ordering field.

### 4.3 CDC changes

A change record represents an operation, not merely a new snapshot:

```json
{
  "order_id": "O-101",
  "operation": "UPDATE",
  "source_position": "illustrative-source-position",
  "source_updated_at": "2026-12-22T08:30:00Z",
  "after": {"amount": 80}
}
```

CDC contracts must define insert, update, delete/tombstone, ordering, bootstrap snapshot, and replay. A delete event must not disappear just because a later-state view ignores it.

### Contract checklist

- Stable entity key and, if events are immutable, stable event ID.
- Source-defined ordering: version, log position, sequence, or another documented mechanism.
- Whether records are events, replacement snapshots, or CDC operations.
- Semantics for delete, correction, duplicate, and conflicting same-version records.
- Time-zone and timestamp precision for event and source-update fields.
- Delivery/batch identity and how a correction points to the record or delivery it supersedes.
- Whether a delivery is complete, provisional, or explicitly empty.

If the source supplies no reliable ordering, do not invent one from file names or arrival time. Record the ambiguity and choose a reconciliation policy with the source owner.

## 5. Choose the processing pattern

### Pattern A: Immutable arrival-time history, derive current state downstream

**Flow:** append every delivery to immutable raw history, preserve source version/operation and arrival metadata, then derive current state and business-date results.

**Pros**

- Preserves evidence of what was delivered and when.
- New corrections naturally arrive as new files rather than overwriting history.
- Supports replay, audit, and alternate downstream interpretations.

**Cons**

- Raw data contains duplicate deliveries and multiple versions.
- Current-state logic must define order, delete behavior, and tie handling.
- Storage and query volume increase; retention and compaction need policy.

**Choose it when:** corrections are possible, replay/audit matter, and the source provides a stable key/order or a reconciliation path.

### Pattern B: Event-date layout plus explicit correction protocol

**Flow:** retain event-date organization, but publish corrections under new immutable object keys with a correction/revision ID. Reconcile manifests and explicitly reprocess affected dates.

**Pros**

- Business-date data remains easy to find.
- Corrections and revisions are visible rather than silently replacing old bytes.
- Can work with a file contract that is already organized by business date.

**Cons**

- Consumers must discover new objects in old prefixes.
- Operational rules are more complex; the same source change can require scanning or reopening old dates.
- Easy to miss a correction if scheduled loads only inspect recent event-date prefixes.

**Choose it when:** event-date path organization is a hard requirement and the platform has dependable old-prefix discovery, reconciliation, and backfill.

### Pattern C: Bounded lookback plus explicit backfill for older changes

**Flow:** process a recent arrival/update window frequently; detect changes older than that window and route them through a targeted backfill/replay procedure.

**Pros**

- Bounds routine processing and provides a simple automatic recovery window.
- Older corrections do not have to trigger an unrestricted full refresh.

**Cons**

- A lookback is not a completeness guarantee.
- The team must monitor late arrivals beyond the window and operate a separate backfill path.
- Filtering on the wrong timestamp can still miss data.

**Choose it when:** most delays are bounded, the distribution is measured, and a monitored exception process exists for outliers.

These patterns can be combined. For example, use immutable arrival-date raw history, a small routine processing window for operational retries, and targeted backfill for corrections outside it.

## 6. Follow the correction through each layer

### 6.1 Object storage

Publish the correction as a **new immutable object with a unique key**, for example:

```text
landing/orders/arrival_date=2026-12-22/batch_id=orders-002/data-0001.jsonl.gz
```

The manifest should record the delivery ID, source range/version where available, object keys, checksum contract, and any superseded delivery/reference. Publish the manifest after the batch objects are complete.

Avoid replacing `event_date=2026-12-20/part-0001` with new bytes. If an upstream system only provides a mutable filename, copy each observed version to a versioned immutable landing key before downstream processing, subject to the source and audit contract.

### 6.2 Stage

A stage is a named Snowflake access point; it does not decide whether a record is new, late, or corrective. Confirm that the stage path and file-selection pattern include the arrival-date prefix where the new correction lands.

If a scheduled `COPY INTO` reads only `event_date = CURRENT_DATE()`, a correction under an older event-date path will not be selected. If Snowpipe is used, a newly created object can trigger ingestion, but replacing the bytes at a previously loaded path/name is not a safe correction mechanism. Snowpipe tracks loaded file metadata by pipe; Snowflake documents that same path/name files can be skipped even if the ETag changes. Use a new object key for a new correction delivery.

### 6.3 File format

A file format describes parsing: delimiters, quoting, compression, and how fields are represented. It does not define business ordering or deduplication.

Ensure the format preserves the fields required for correction logic:

- source key and event ID;
- source version or sequence;
- operation, including deletes when relevant;
- `event_time` and source update timestamp;
- delivery/arrival metadata.

Parse timestamps with an explicit timezone/format contract. Do not compare ambiguous local timestamps as if they were UTC.

### 6.4 `COPY INTO` and Snowpipe

File-load tracking answers a file-level question: **has this file identity been loaded by this loading mechanism?** It does not answer **is this business record the latest correct version?**

- `COPY INTO` normally skips files that Snowflake already recorded as loaded. Snowflake documents that modifying and restaging a file can produce a new checksum and make it eligible for loading again; `FORCE` can reload an already-recorded unchanged file. Either can introduce duplicate rows unless the target/reconciliation is designed for it. Do not rely on overwriting a key as the correction contract.
- Snowpipe uses file-loading metadata associated with its pipe. Recreating a pipe can remove that history, and a refresh/reload can produce duplicates. Snowflake documents same path/name behavior, so a correction should be a new object key rather than a same-name overwrite.
- Load history, query history, and pipe history are operational evidence. They do not replace source versioning, business-key deduplication, or row-level reconciliation.

For ordinary corrections, ingest the new correction file normally. Use `FORCE` only for a deliberately controlled replay, preferably into an isolated replay/staging target followed by validation and idempotent reconciliation. See [the base ingestion guide](../Snowflake_ingestion.md) for the replay discussion.

### 6.5 Raw table: preserve what arrived

For correction-capable feeds, make the raw layer sufficiently append-oriented to preserve the observed source versions and lineage. An illustrative table:

```sql
CREATE TABLE raw_order_changes (
    order_id            STRING,
    event_id            STRING,
    source_version      NUMBER,
    source_position     STRING,
    operation           STRING,
    event_time          TIMESTAMP_TZ,
    source_updated_at   TIMESTAMP_TZ,
    arrival_time        TIMESTAMP_TZ,
    amount              NUMBER(18,2),
    delivery_id         STRING,
    source_filename     STRING,
    source_row_number   NUMBER,
    payload             VARIANT,
    loaded_at           TIMESTAMP_TZ DEFAULT CURRENT_TIMESTAMP()
);
```

The exact columns depend on the source. For example, a source without versioning may supply a CDC log sequence; an immutable event source may need event ID and producer partition/offset instead. Avoid pretending that arbitrary string timestamps or source positions are comparable.

Raw history can contain repeated deliveries. Deduplicate by the source contract before deriving state; do not erase an earlier source version if audit or replay requires it.

### 6.6 Current state and business marts

For replacement-state data, select the latest valid source version per business key, then use a `MERGE` or equivalent idempotent operation to update current state. For CDC, apply ordered inserts/updates/deletes according to the source contract.

For event-date aggregates, a correction can change an old date's result. Recompute the affected date(s), or apply a carefully designed delta if the business semantics and idempotency permit it.

If a correction changes an event's business date from Dec 20 to Dec 21, the affected set includes **both** dates:

```text
old event date: Dec 20 → remove/revise the old contribution
new event date: Dec 21 → add the corrected contribution
```

Only recalculating the new date leaves the old aggregate overstated.

## 7. Worked example: delayed order correction

### 7.1 Source facts

The source first sends:

```json
{
  "order_id": "O-101",
  "event_id": "order-state-O-101-v1",
  "source_version": 1,
  "operation": "UPSERT",
  "event_time": "2026-12-20T14:30:00Z",
  "source_updated_at": "2026-12-20T14:30:00Z",
  "amount": 100
}
```

Two days later it sends:

```json
{
  "order_id": "O-101",
  "event_id": "order-state-O-101-v2",
  "source_version": 2,
  "operation": "UPSERT",
  "event_time": "2026-12-20T14:30:00Z",
  "source_updated_at": "2026-12-22T08:30:00Z",
  "amount": 80
}
```

The input/output values are illustrative. Assume the source guarantees that `source_version` strictly increases for each `order_id`, and ties are treated as a data-quality conflict.

### 7.2 Raw history

Keep both rows and annotate when/how they arrived:

| order_id | source_version | event_time | arrival_time | amount | delivery |
|---|---:|---|---|---:|---|
| O-101 | 1 | Dec 20 14:30 UTC | Dec 20 15:00 UTC | 100 | orders-001 |
| O-101 | 2 | Dec 20 14:30 UTC | Dec 22 09:00 UTC | 80 | orders-002 |

The stage and file format make both source files readable; `COPY`/Snowpipe load both files under distinct keys. Raw retains the evidence. Business logic then selects source version 2.

### 7.3 Select the winning source version

```sql
WITH ranked_changes AS (
    SELECT
        order_id,
        source_version,
        operation,
        event_time,
        source_updated_at,
        amount,
        loaded_at,
        ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY source_version DESC, loaded_at DESC
        ) AS row_num
    FROM raw_order_changes
)
SELECT
    order_id,
    source_version,
    event_time,
    source_updated_at,
    amount
FROM ranked_changes
WHERE row_num = 1
  AND operation <> 'DELETE';
```

The example assumes a replacement-state feed, an integer source version, and a UTC business date. Convert to the contract's business timezone before deriving a date if it is not UTC. The final `loaded_at` tie-breaker makes duplicate copies of the same version repeatable, but **does not resolve two conflicting payloads with the same source version**. Such conflicts should be detected and quarantined or reconciled with the source, not arbitrarily resolved by arrival order.

The query ranks operations before filtering the latest `DELETE`; filtering deletes inside the CTE first would resurrect an older `UPSERT`. For CDC, use source-defined ordering and include tombstones in current-state application.

### 7.4 Merge replacement state without regressing versions

For a replacement-state feed, keep the latest source version in the current-state table. Retain a tombstone (`operation = 'DELETE'`) instead of physically removing the row, so a replayed older version cannot reinsert a deleted entity.

```sql
MERGE INTO curated_order_state AS target
USING (
    WITH ranked_changes AS (
        SELECT
            order_id,
            source_version,
            operation,
            event_time,
            source_updated_at,
            amount,
            loaded_at,
            ROW_NUMBER() OVER (
                PARTITION BY order_id
                ORDER BY source_version DESC, loaded_at DESC
            ) AS row_num
        FROM raw_order_changes
    )
    SELECT
        order_id,
        source_version,
        operation,
        event_time,
        source_updated_at,
        amount,
        loaded_at
    FROM ranked_changes
    WHERE row_num = 1
) AS source
ON target.order_id = source.order_id
WHEN MATCHED
  AND source.source_version > target.source_version
THEN UPDATE SET
    source_version = source.source_version,
    operation = source.operation,
    event_time = source.event_time,
    source_updated_at = source.source_updated_at,
    amount = source.amount,
    loaded_at = source.loaded_at
WHEN NOT MATCHED THEN INSERT (
    order_id, source_version, operation, event_time,
    source_updated_at, amount, loaded_at
)
VALUES (
    source.order_id, source.source_version, source.operation, source.event_time,
    source.source_updated_at, source.amount, source.loaded_at
);
```

The source subquery must produce at most one row per `order_id`; otherwise a `MERGE` can be ambiguous. Validate conflicting records with the same key and version before this step. The table should enforce one current-state row per `order_id` through the pipeline's logic; a declared standard-table primary key alone should not be assumed to enforce uniqueness.

This example reads all raw history to make the ordering rule visible. At scale, constrain the source to newly arrived records using a durable processing cursor or a measured overlap window, while retaining the target-version check so replayed older rows cannot regress state.

Expose live orders to consumers with a view or downstream model:

```sql
SELECT *
FROM curated_order_state
WHERE operation <> 'DELETE';
```

`source_version` must have the source's true ordering semantics. If the source uses a compound log position, compare it using a source-aware ordering strategy rather than lexical string order.

### 7.5 Recompute the business-date result

If the correction changes amount from 100 to 80, the daily result for Dec 20 changes by -20. A simple and safe first design is to recompute the affected date from the current-state model:

```sql
SELECT
    event_time::DATE AS event_date,
    SUM(amount) AS revenue
FROM curated_orders_current
WHERE event_time::DATE = '2026-12-20'
GROUP BY event_time::DATE;
```

This example assumes `event_time` is represented in the business timezone used for the date. Otherwise, convert to the agreed timezone before deriving `event_date`. If a correction changes `event_time`, determine the old date before replacing the current state and recompute both the old and new date. A change table or affected-key/date queue can record those dates explicitly.

## 8. Bad and good incremental processing

### Decision: which timestamp drives incremental selection?

**Context:** A dbt model processes order changes daily. A correction with an old `event_time` can arrive today.

**Trap:** “The latest event date is the processing checkpoint.”

**Bad approach**

```sql
{% if is_incremental() %}
WHERE event_time >= (
    SELECT DATEADD('day', -3, MAX(event_time))
    FROM {{ this }}
)
{% endif %}
```

**Why bad:** if the model has already processed Dec 20 and a correction for Dec 20 arrives on Dec 22, the event timestamp remains old. If it falls outside the chosen lookback, the row is not selected, even though it is newly arrived. Increasing the window only postpones the problem; corrections older than that larger window can still be missed.

**Good approach:** use a reliable ingestion/change cursor to find newly delivered raw records, then use business keys and source ordering to update state. The following illustrative dbt model limits routine input to a recent `loaded_at` window, chooses one candidate per order, and excludes candidates that are not newer than the current target:

```sql
{{ config(materialized='incremental', unique_key='order_id') }}

WITH candidates AS (
    SELECT
        order_id,
        source_version,
        operation,
        event_time,
        source_updated_at,
        amount,
        loaded_at
    FROM {{ source('raw', 'order_changes') }}
{% if is_incremental() %}
    WHERE loaded_at >= DATEADD('day', -3, CURRENT_TIMESTAMP())
{% endif %}
),
latest_candidate AS (
    SELECT *
    FROM candidates
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY order_id
        ORDER BY source_version DESC, loaded_at DESC
    ) = 1
),
eligible AS (
    SELECT source.*
    FROM latest_candidate AS source
{% if is_incremental() %}
    WHERE NOT EXISTS (
        SELECT 1
        FROM {{ this }} AS target
        WHERE target.order_id = source.order_id
          AND target.source_version >= source.source_version
    )
{% endif %}
)
SELECT * FROM eligible
```

The `unique_key` tells dbt how to match output rows; it is not a source ordering rule. This model keeps a newer source version from being replaced by an older replay and preserves a newest `DELETE` tombstone. Detect conflicting payloads for the same key/version separately. Serialize concurrent model runs or provide an equivalent concurrency control. Here `loaded_at` means when the row became available in raw for processing, not when the business event happened. The three-day value is illustrative, not a universal recommendation.

**Important:** a time lookback on `loaded_at` helps with retries and recent processing overlap. A correction loaded to raw today is selected even if its `event_time` is months old. But if raw data was loaded and then not processed until after it ages beyond the lookback, the ordinary model filter can miss it. The lookback also does not replace a durable source checkpoint, source ordering, or a path for targeted backfills. If the file was never discovered/loaded, a dbt filter cannot recover it. Monitor object-to-raw reconciliation separately.

**Trade-offs**

- A wider arrival-time lookback tolerates processing outages and duplicate reruns but scans/reprocesses more data.
- A narrow cursor is cheaper but requires durable progress and careful handling of equal timestamps and transaction boundaries.
- Source-version reconciliation can be more reliable than timestamps but depends on the producer providing valid versions.

**Verification:** process version 1, then deliver version 2 with the same event date but a later arrival time. Confirm raw retains both, current state selects version 2, and the daily total is recomputed.

> **Senior insight:** use arrival/change metadata to discover newly received changes; use source semantics to decide which state wins; use event time to attribute the business result.

## 9. What if data is delayed?

A missed delivery is not automatically a bad data batch. It is a freshness/SLA event that needs an explicit consumer policy.

Assume an illustrative contract: a daily delivery for Dec 20 is expected by Dec 21 at 08:00 UTC.

```text
Dec 21 08:00 UTC: no verified delivery → alert; mark the date incomplete/provisional by policy
Dec 22 09:00 UTC: delivery arrives → publish and verify; load to raw; reconcile
After load: apply source ordering; update current state; recompute Dec 20 result
```

Choose one of these consumer behaviors:

| Policy | User-visible behavior | Appropriate when |
|---|---|---|
| Hold for completeness | Do not publish a final result until required deliveries are verified | Partial results could cause financial, regulatory, or operational harm |
| Publish provisional values | Display current partial result with an explicit incomplete/provisional state, then update later | Fast operational visibility matters and consumers can interpret provisional data |
| Close after a lateness window | Accept normal delays until a declared deadline; process later corrections through backfill/revision | There is a measured delay distribution and an agreed close/reopen process |
| Require approval after close | Route post-close corrections for an auditable approval before changing published results | Closed accounting periods or governed reporting |

An alert means “the delivery contract was missed,” not necessarily “reject future data.” Preserve and process valid late files according to the correction policy.

### Watermarks and allowed lateness

Streaming engines may use event-time watermarks to decide how long to keep a window open for late records. A watermark is an engine-specific processing rule, not proof that older events cannot arrive. In a Snowflake batch pipeline, an analogous business policy can be implemented with an allowed-lateness window plus a targeted backfill process; Snowflake does not automatically apply a universal event-time watermark to arbitrary tables.

### Lookback is not a guarantee

A three-day lookback can recover a correction loaded to raw today, even if its event time is much older. It cannot help if:

- the object was not discovered or loaded;
- the raw row was loaded but not processed before it aged out of the `loaded_at` window, and no targeted backfill exists;
- the model filters on `event_time` and excludes the newly arrived correction;
- the source provides no reliable key/order to identify the winning state.

Measure source delay, alert on outliers, and define a backfill route for data outside the routine window.

## 10. Snowflake and dbt implementation boundaries

| Layer | Responsibility | Does not automatically solve |
|---|---|---|
| Object storage | Preserve delivery files and their identity/retention | Which record version is business-correct |
| Stage | Expose a configured location to Snowflake | Find all historical corrections or determine business completeness |
| File format | Parse bytes into fields | Deduplicate records, order versions, or apply corrections |
| `COPY INTO` / Snowpipe | Load discovered files and report file/load outcomes | Guarantee business-level exactly-once state |
| Raw table | Retain source values, operation, ordering and arrival lineage | Current-state correctness unless explicitly modeled |
| dbt model | Build current state, aggregates, and downstream contracts | Recover a file that was never loaded or resolve undefined source semantics |
| Orchestrator/operations | Schedule checks, alert, and coordinate controlled replay | Make a non-idempotent model safe merely by retrying it |

### `COPY INTO` and corrections

Use a new immutable file name/path for each correction delivery. Snowflake load metadata is file-oriented. The exact behavior of reloading changed files depends on the loading mechanism and its metadata; do not make same-name overwrite your correction design.

`FORCE = TRUE` is for deliberate reload scenarios, not a general “apply correction” switch. If the rows are loaded directly into a raw table that already contains the original delivery, the load may duplicate records. Prefer an isolated replay/staging target, validate the replay, then merge/deduplicate according to the source key and version.

### Snowpipe and corrections

Snowpipe responds to newly staged files using cloud event notifications and pipe metadata. Use a new object key for each correction. Do not rely on overwriting the same path/name and expecting Snowpipe to treat changed bytes as a new business delivery. Recreating a pipe or refreshing historical files can affect load history and cause duplicates; review current Snowflake behavior before recovery.

### Raw table contract

For change-oriented sources, store enough information to reconstruct what happened:

- business key and event ID;
- operation (including delete/tombstone where applicable);
- source version or log position;
- event and source-update timestamps;
- arrival/load timestamps;
- delivery ID, file name, row number, and schema version.

Raw can be append-only by design even when the curated current-state table is mutable. This separation makes it possible to rederive current state without destroying source evidence.

### dbt current state versus event history

Use an incremental `unique_key` when a model's intended output is one current row per entity and the source supports a stable key. A `unique_key` config does not deduplicate ambiguous source rows by itself; deduplicate/order the incoming set before merge. For an event-history model, preserve distinct event IDs and do not collapse updates into one row unless the desired contract is explicitly current state.

For daily aggregates, rebuild only dates affected by newly processed changes when that is safe. If an update moves an entity between dates, record and rebuild both old and new dates. If the impacted set is unavailable, use a broader but bounded backfill with validation rather than silently leaving stale aggregates.

## 11. Replay and recovery runbook

Replay should be a controlled workflow, not an ad hoc `FORCE` command.

1. **Identify the delivery:** source, batch ID, object keys, event/source range, and expected schema/version.
2. **Find the failure boundary:** was the source not read, file not published, manifest incomplete, file not loaded, record rejected, or transformation not applied?
3. **Preserve original evidence:** retain original objects and load/run IDs; corrections use new object keys and delivery IDs.
4. **Choose replay scope:** one file, one batch, affected keys, or affected business dates. State why broader replay is not required.
5. **Load to an isolated replay target** when the same rows might otherwise duplicate production raw data.
6. **Validate before merge:** expected object set, rows, keys, source versions, operations, rejected rows, and checksums according to the contract.
7. **Apply idempotently:** use the source key/order or event ID. For CDC, apply deletes and updates correctly.
8. **Rebuild affected outputs:** include both old and new business dates if a correction moved an event.
9. **Reconcile and record evidence:** counts, duplicate/conflict checks, final source watermark, model run ID, and approval if needed.
10. **Close the incident:** update the delivery status and retain evidence for the agreed audit period.

### Recovery choices

| Method | Pros | Risks / costs |
|---|---|---|
| Re-run normal file discovery | Keeps normal path and load semantics | May skip files already recorded as loaded; metadata retention and naming matter |
| `COPY FORCE` into production target | Fast to issue | Can duplicate rows; file reload does not apply business correction semantics |
| Load to replay table then reconcile | Isolates duplicates and allows validation | Extra storage/compute and an explicit merge/reconciliation step |
| Targeted dbt/backfill for affected dates | Limits downstream work when impacted dates are known | Must include old and new dates and prove source completeness |
| Full rebuild | Simplest logical reset for small datasets | Can be expensive, slow, and disruptive; does not repair a missing source delivery by itself |

## 12. Monitoring and debugging

Monitor delivery timing, load outcomes, and business-time effects separately.

| Signal | Example question |
|---|---|
| Expected versus verified batches | Did the source deliver the complete batch before its deadline? |
| `arrival_time - event_time` distribution | Are events arriving later than usual? |
| Source update to arrival lag | Is the source or extraction path delaying corrections? |
| Correction and late-event counts | Is a feed's behavior changing or violating its contract? |
| Source-version conflicts | Did the same key/version arrive with different content? |
| Object-to-load reconciliation | Is every expected delivery represented in Snowflake load history/raw? |
| Raw-to-curated reconciliation | Did new raw versions affect current state and aggregates? |
| Oldest affected date / backfill queue age | Are corrections outside the routine processing window stuck? |
| Provisional/final status and reopen count | Are downstream users seeing incomplete or revised results clearly? |

Use distinct status states where useful:

```text
EXPECTED → ARRIVED → VERIFIED → LOADED → RECONCILED → FINAL
                    ↘ REJECTED       ↘ PROVISIONAL / REOPENED
```

### Symptom-first debugging

| Symptom | Check in order |
|---|---|
| Partner says correction was sent, but no object exists | Source delivery ID → producer/extractor logs → storage account and arrival prefix → permission/failed upload |
| Object exists, but no Snowflake load | Stage path/file-selection pattern → notification/pipe state or COPY selection → Snowflake load history |
| File load is successful, but current state is old | Raw row present? → source version/order? → dedup predicate? → merge key and model filter |
| Current state is correct, but daily total is old | Was affected old event date recomputed? → if event date changed, were both old/new dates rebuilt? |
| Same file replay duplicated rows | Did `FORCE` load to production? → compare delivery IDs/event IDs → isolate and reconcile duplicates |
| Correction conflicts with same source version | Preserve both rows → quarantine/alert → request source-side resolution; do not use arrival time as an undocumented winner |
| Daily dashboard is stale during a missed delivery | Check SLA status and provisional/final policy → communicate incompleteness → update after verified recovery |

Never confuse a successful file load with a successfully applied correction. They are different checkpoints and need separate evidence.

## 13. Architecture decision example

**Requirement:** daily order totals must be visible by 09:00 UTC. Source corrections can arrive several days late. Reports must show whether a date is final or provisional; finance needs an audit trail.

### Bad approach

Partition only by `event_date`, scan only today's prefix, overwrite the previous file for corrections, and treat a successful `COPY` as final.

**Why bad:** a correction for an old event date can land outside the selected prefix; overwrite obscures history and may not trigger the intended Snowpipe load; file-level success says nothing about downstream state or aggregate recomputation.

### Good approach

1. Land immutable deliveries by `arrival_date` and `batch_id`; include event time, source version/operation, and correction reference.
2. Publish a manifest after each complete delivery.
3. Load newly named correction files to append-oriented raw history.
4. Reconcile raw records by source key/order to build current state.
5. Find affected event dates and recompute their aggregates; reopen a prior date when a correction affects it.
6. Mark results provisional until the agreed close/lateness condition is met; route later changes through the correction/backfill procedure.
7. Retain original files and run/load IDs through the required replay/audit window.

### Trade-offs

- **Pros:** preserves lineage, late files are discoverable, corrections can be replayed, and the dashboard can distinguish incomplete from finalized data.
- **Cons:** needs an explicit correction state machine, source ordering, targeted recomputation, additional storage, and operational ownership for reopened periods.
- **Alternative:** if the source guarantees a strict bounded lateness and corrections are impossible after close, a simpler event-date layout plus bounded backfill may be sufficient.

### Verification

Test the same order twice: first version 1 with amount 100, then version 2 with amount 80 arriving two days later. Verify:

1. both deliveries are independently addressable and their manifests validate;
2. Snowflake load history shows the distinct files;
3. raw history retains both source versions and their arrival metadata;
4. current state selects version 2;
5. Dec 20 aggregate changes from 100 to 80;
6. replaying version 2 again does not change the final result or duplicate the business state;
7. dashboards show the delivery gap and correction/reopen status.

> **Architecture insight:** define when a result becomes provisional, final, and reopenable before choosing event-date partitions or an incremental model. The correction path is part of the data contract.

## 14. Self-check

1. What is the difference between a late arrival and a late correction?
2. Why can an old `event_date` path hide a newly arrived file from a current-day scan?
3. Why should a correction use a new object key instead of overwriting a file already loaded by Snowpipe?
4. Which timestamp should identify newly arrived raw changes, and which timestamp should assign a business date?
5. Why does `FORCE = TRUE` not mean “apply the latest correction”?
6. If an update changes an order's business date, which aggregate dates need rebuilding?
7. What should happen when data arrives after the normal lookback or close deadline?
8. Which evidence proves a file was loaded, and which separate evidence proves the business correction was reconciled?

## 15. Further reading

- [Snowflake `COPY INTO <table>`](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table)
- [Snowflake load metadata and data loading considerations](https://docs.snowflake.com/en/user-guide/data-load-considerations-load)
- [Introduction to Snowpipe](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro)
- [Managing Snowpipe](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-manage)
- [dbt incremental models and unique keys](https://docs.getdbt.com/docs/build/incremental-models)
- [Data loading patterns](../03_data_loading_patterns.md)
- [Incremental processing and recovery](../04_incremental_processing.md)
- [Files in object storage](01_files_in_object_storage.md)
