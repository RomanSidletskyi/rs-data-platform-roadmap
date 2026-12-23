# Incremental Processing: Streams, Tasks, Dynamic Tables, and External Orchestration

## The Problem

Incremental processing avoids rebuilding all target data for every run. A correct design must define source change semantics, stable keys, transaction boundaries, deletes, late records, retries, freshness, and recovery. The Snowflake feature choice comes after those semantics.

This guide assumes basic SQL and Snowflake tables. Its central example answers: **what happens if a stream is read, the first write succeeds, and the next step fails?** You will learn to identify the commit boundary, reproduce a rollback, and choose between an atomic Snowflake transaction and durable staging for longer workflows. The lab uses illustrative names and incurs Snowflake compute and storage costs.

## Streams and Tasks: Explicit Processing

A stream exposes change information for supported objects. A task schedules SQL or procedure execution and can be linked into a task graph. This is useful when engineers need explicit transformation steps, branching, custom SQL, or platform-native scheduling.

### Mental model: a bookmark, not a queue of events

A stream stores an **offset** into a source object's change history, not an independent copy of the rows. A standard stream exposes the *net difference* between that offset and a later transactional point, not every intermediate event. An update normally appears as a `DELETE` before-image and an `INSERT` after-image, both with `METADATA$ISUPDATE = TRUE`; an insert followed by an update within the same interval can instead appear as a single insert with `METADATA$ISUPDATE = FALSE`. A row inserted and deleted within the interval may disappear from the net result.

The metadata columns include `METADATA$ACTION`, `METADATA$ISUPDATE`, and `METADATA$ROW_ID`. Row ID identifies a source row under the documented conditions; it is not automatically a business event ID or version. Do not ignore delete records or assume `ROW_NUMBER()` ordered only by a potentially tied timestamp identifies the correct current row. A mutable-table-to-current-state merge must define unique keys, update-before versus delete semantics, ordering, and late corrections. An event log needing every intermediate change requires a source that actually preserves those events.

By default, a newly created stream starts at the source's current version and does **not** load pre-existing rows into an empty target. Plan a consistent bootstrap plus change capture; `SHOW_INITIAL_ROWS = TRUE` is one option for supported sources. See [CREATE STREAM](https://docs.snowflake.com/en/sql-reference/sql/create-stream) for its first-consumption behavior.

### How the stream offset moves

```mermaid
sequenceDiagram
    participant SRC as Source table
    participant ST as Stream offset
    participant TX as Snowflake transaction
    participant TGT as Target tables
    Note over ST: Offset T0
    SRC->>SRC: Changes commit before T1
    TX->>ST: DML reads changes T0 to transaction start T1
    TX->>TGT: Write one or more targets
    alt All steps succeed
        TX->>TGT: COMMIT writes
        Note over ST: Offset advances to T1
    else A step fails and handler rolls back
        TX->>TGT: ROLLBACK writes
        Note over ST: Offset remains at T0
    end
```

A plain `SELECT` does not consume the stream. When a DML transaction reads a stream and **commits**, the offset advances to the transaction's start time; a rollback leaves it at the previous offset. Source commits after transaction start belong to a later interval. Re-reading inside the same transaction sees the same stream interval. A successful DML consumes the entire interval even if its query filters out some or all rows.

After rollback, the next transaction can see **additional** source changes, and a standard stream recomputes the net delta; do not assume an identical batch or every intermediate event. Once committed, the stream no longer provides that interval to its next consumer. Recreating a stream can also move its offset, so do not treat `CREATE OR REPLACE STREAM` as a harmless retry.

| Situation | First write | Stream offset | Recovery |
| --- | --- | --- | --- |
| Both writes in one transaction; error followed by rollback | Undone | Unchanged | Retry while source history is retained |
| Both writes in one transaction; error followed by commit | Earlier successful write commits | Advances if that write consumed the stream | Reconcile partial results; rollback is too late |
| First write autocommits; later write fails | Already committed | Already advanced | Retry from retained staging, not the stream |
| Both writes commit; caller loses acknowledgement | Committed, but caller may not know | Advanced | Inspect durable state and reconcile before retry |

### The failure boundary: autocommit versus an explicit transaction

**Context:** Copy changes into a staging table, then write a second Snowflake table. Both writes must succeed together.

**Trap:** “If the second statement fails, Snowflake automatically rolls back the first one and resets the stream.”

**Bad approach**

With default `AUTOCOMMIT = TRUE`, run the two DML statements separately, outside an explicit transaction:

```sql
INSERT INTO order_stage SELECT * FROM order_stream;
INSERT INTO order_output SELECT * FROM order_stage; -- later fails
```

**Why bad:** The first statement commits independently, advances the stream and makes staging durable. The second statement failing does not undo that commit. Retrying only by reading the stream again will not recover the original interval. Staging might still contain it, but only if it was retained and can be identified and replayed.

**Good approach:** Put the stream read and both Snowflake writes in one explicit transaction, roll back on failure, and propagate the error. The runnable lab below demonstrates this on the same kind of input and two destinations.

**Why good:** On rollback, both writes are undone and the offset remains unchanged. On commit, the writes and offset advancement are committed together.

**Important:** A failed statement inside an explicit Snowflake transaction rolls back that *statement*, not automatically the whole transaction. The transaction remains active and a later `COMMIT` could commit earlier successful statements. Error handling must explicitly roll back or otherwise ensure the transaction cannot commit. Tasks require `AUTOCOMMIT = TRUE`; an explicit transaction still works.

**Trade-offs:** One atomic unit is easier to reason about but holds transaction and stream resources until completion and couples the steps. Do not include slow external calls. DDL, including CTAS, implicitly commits an active transaction; create tables and procedures beforehand. Nested procedure transactions are separate scoped transactions, not savepoints: an inner commit is not undone by an outer rollback.

**Verification:** Force a failure after the first write; check both target tables and the stream before retrying. Then remove the failure and confirm that both targets contain the expected changes and the stream interval was consumed. Compare the autocommit path in an isolated lab.

> **Senior insight:** The offset follows the transaction that consumes it—not the overall task, task graph, or business workflow.

### Lab: rollback after staging, then retry

Run in an isolated scratch database/schema using a role that can create tables, streams and procedures and use a running warehouse. Names below are unqualified and deliberately do not overwrite existing objects. Start with an empty source; the lab records CDC metadata rather than building a current-state orders table. Use a single session for setup and calls, with no concurrent consumers or source writes during verification. The procedure owns its complete transaction; call it outside another explicit transaction.

Create objects **before** the transaction:

```sql
CREATE TABLE lab_orders (order_id NUMBER, status VARCHAR);
CREATE STREAM lab_orders_stream ON TABLE lab_orders;

CREATE TABLE lab_order_stage (
  batch_id VARCHAR, order_id NUMBER, status VARCHAR,
  action VARCHAR, is_update BOOLEAN, row_id VARCHAR
);
CREATE TABLE lab_order_output (
  batch_id VARCHAR, order_id NUMBER, status VARCHAR,
  action VARCHAR, is_update BOOLEAN, row_id VARCHAR
);

CREATE PROCEDURE lab_process_orders(simulate_failure BOOLEAN)
RETURNS VARCHAR
LANGUAGE SQL
AS
$$
DECLARE
  batch_id VARCHAR DEFAULT UUID_STRING();
  simulated_error EXCEPTION (-20001, 'Simulated failure after staging');
BEGIN
  BEGIN TRANSACTION;

  INSERT INTO lab_order_stage
    (batch_id, order_id, status, action, is_update, row_id)
  SELECT :batch_id, order_id, status,
         METADATA$ACTION, METADATA$ISUPDATE, METADATA$ROW_ID
  FROM lab_orders_stream;

  IF (simulate_failure) THEN
    RAISE simulated_error;
  END IF;

  INSERT INTO lab_order_output
    (batch_id, order_id, status, action, is_update, row_id)
  SELECT batch_id, order_id, status, action, is_update, row_id
  FROM lab_order_stage
  WHERE batch_id = :batch_id;

  COMMIT;
  RETURN batch_id;
EXCEPTION
  WHEN OTHER THEN
    ROLLBACK;
    RAISE;
END;
$$;
```

Exercise the failure and retry. The failed `CALL` intentionally returns an error; run the subsequent checks separately:

```sql
INSERT INTO lab_orders VALUES (101, 'new'), (102, 'new');
SELECT order_id, status, METADATA$ACTION FROM lab_orders_stream ORDER BY order_id;
-- Expected: two INSERT rows. SELECT does not consume them.

CALL lab_process_orders(TRUE); -- expected error after the staging INSERT

SELECT COUNT(*) AS stage_rows FROM lab_order_stage;   -- 0
SELECT COUNT(*) AS output_rows FROM lab_order_output; -- 0
SELECT order_id, status, METADATA$ACTION FROM lab_orders_stream ORDER BY order_id;
-- Still two INSERT rows: the first write and offset advancement rolled back.

CALL lab_process_orders(FALSE); -- returns a batch ID after COMMIT
SELECT COUNT(*) AS stage_rows FROM lab_order_stage;   -- 2
SELECT COUNT(*) AS output_rows FROM lab_order_output; -- 2, same batch ID and rows
SELECT COUNT(*) AS remaining_changes FROM lab_orders_stream; -- 0
```

For an update example, run `UPDATE lab_orders SET status = 'paid' WHERE order_id = 101;`, inspect the stream, and observe the before/after pair before calling the procedure again. For a delete, inspect the `DELETE` record. These CDC records are intentionally retained in both lab tables; interpreting them into a current-state table requires the separate business rules above.

An unhandled error before the procedure's commit prevents reaching `COMMIT`; an active transaction left at procedure exit is rolled back with an error. The explicit handler makes the intent visible and rethrows rather than reporting success. If a client loses its connection around commit, it must reconcile durable output/batch state before retrying: it may not know whether the commit succeeded.

Remove the scratch objects when done:

```sql
DROP PROCEDURE lab_process_orders(BOOLEAN);
DROP STREAM lab_orders_stream;
DROP TABLE lab_order_output;
DROP TABLE lab_order_stage;
DROP TABLE lab_orders;
```

The lab has not been executed against a live Snowflake account; verify it in your own scratch environment. See Snowflake's [transactions](https://docs.snowflake.com/en/sql-reference/transactions), [stream examples](https://docs.snowflake.com/en/user-guide/streams-examples), and [exception handling](https://docs.snowflake.com/en/developer-guide/snowflake-scripting/exceptions).

### When processing cannot fit in one transaction

**Context:** A task consumes CDC, but a separate task, external API, or another system performs the next step later.

**Trap:** A task graph or an Airflow retry turns several independently committed steps into one atomic transaction.

**Bad approach:** Commit a stream-to-stage insert, then let a later task fail; retry by reading the same stream and assume the old batch is still there.

**Good approach:** Atomically commit the full stream interval to a **durable batch table** with a batch identifier and a batch manifest/status in the same Snowflake transaction. A later worker reads that batch, writes its output, and records completion. Retain the batch until processing and reconciliation succeed. Use stable source event/version identifiers and an idempotent target or deduplication contract; ensure only one worker owns a batch at a time. If target writes and completion status are in Snowflake, commit those together. Alert and retry failed or abandoned batches; quarantine poison records with an owner and replay procedure.

**Why good:** After the first commit the stream has advanced, but the batch—not the stream—is now the replay source. A downstream failure does not erase the staged data. A retry after an uncertain outcome can repeat a side effect, so the receiving system must support idempotency keys or reconciliation; Snowflake cannot atomically roll back an already completed external API call.

**Trade-offs:** Durable staging costs storage and needs retention, access control, monitoring, batch ownership and cleanup. An event/version ID and ordering policy are application contracts, not automatically supplied by a stream. A standard stream is a net delta and is not an immutable event archive.

**Verification:** Inject failures before the first commit, after staging commits, during downstream processing, and after the external side effect but before its acknowledgement. Check stage, manifest, stream offset and target in each case; retry and reconcile counts and logical keys. For an external system, verify duplicate suppression using the same idempotency key.

> **Architecture insight:** Choose the recovery source at every commit boundary: before staging commits it is the stream's retained source history; afterward it is the durable batch and its processing state.

### Retention, multiple consumers, and recovery

- **Staleness:** A stream can become stale when its offset falls outside retained source history. Monitor `STALE` and `STALE_AFTER` with `SHOW STREAMS`, task failures and suspended tasks; consume before the deadline. `SYSTEM$STREAM_HAS_DATA` can help prevent staleness only when the stream is empty and the function returns `FALSE`. If stale, unconsumed changes are no longer available from that stream: reconcile/backfill from a retained source or rebuild a consistent snapshot, then re-establish change tracking. Recreating a stream alone is not recovery.
- **Independent consumers:** Each consumer that needs the same changes independently should have its own stream on the source, or consume a durable shared staging layer. A successful consuming transaction advances the shared stream for subsequent transactions; a plain `SELECT` does not.
- **Replay versus retry:** A rollback permits a later read from the unchanged offset while history remains available. Replay after a successful commit requires retained staged batches, an upstream event log, or another verified recovery source; do not assume the stream is a durable replay log.
- **Observability:** Track task run state and errors, batch status/age, target reconciliation and stream staleness. Alert on repeated failures and suspended tasks, not merely on missing rows.

### Run only when there is work

For the lab procedure above, a scheduled task can check for changes before it runs. Create it before lab cleanup; the task owner needs the relevant task, procedure, stream and compute privileges:

```sql
CREATE TASK lab_apply_order_changes
  SCHEDULE = '5 MINUTE'
  WHEN SYSTEM$STREAM_HAS_DATA('lab_orders_stream')
AS
  CALL lab_process_orders(FALSE);

ALTER TASK lab_apply_order_changes RESUME;
```

Omitting `WAREHOUSE` makes this a serverless task. Tasks are created suspended and must be resumed. The `WHEN` check avoids starting compute when it returns false, but can return **true for an empty stream**, and evaluations have a nominal cloud-services charge. Monitor task history and serverless costs; the condition is not an exactly-once guarantee. See [SYSTEM$STREAM_HAS_DATA](https://docs.snowflake.com/en/sql-reference/functions/system_stream_has_data) and [CREATE TASK](https://docs.snowflake.com/en/sql-reference/sql/create-task).

For predictable lab verification, suspend the task before the manual calls; otherwise it may consume the changes first. When finished, `ALTER TASK lab_apply_order_changes SUSPEND;` and `DROP TASK lab_apply_order_changes;` before dropping the procedure and stream.

### Task options at a glance

A task runs one SQL statement, a procedure call, or a Snowflake Scripting block. The fragments below are **individual illustrations**, not one valid combined task definition: some options are mutually exclusive or apply only to root, child, triggered, or serverless tasks. Names and values are illustrative. See [CREATE TASK](https://docs.snowflake.com/en/sql-reference/sql/create-task) for current syntax, defaults, ranges and privileges.

| Option | Purpose and example |
| --- | --- |
| `OR REPLACE` / `IF NOT EXISTS` | Replace an object or leave an existing one untouched: `CREATE TASK IF NOT EXISTS t ...`. Mutually exclusive; replacement creates a suspended task and resets serverless sizing history. |
| `WAREHOUSE` | User-managed compute: `WAREHOUSE = transform_wh`. Omit for serverless. |
| `USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE` | Initial serverless size before sufficient run history: `... = 'XSMALL'`; do not combine with `WAREHOUSE`. |
| `SCHEDULE` | Schedule a standalone or root task: `SCHEDULE = '5 MINUTE'` or `SCHEDULE = 'USING CRON 0 2 * * * UTC'`. Child tasks do not have their own schedule. |
| `WHEN` | Gate a run: `WHEN SYSTEM$STREAM_HAS_DATA('orders_stream')`. With a schedule, it checks at scheduled times; without one, a supported stream condition can define a triggered task. |
| `USER_TASK_MINIMUM_TRIGGER_INTERVAL_IN_SECONDS` | Control the minimum interval between triggered runs: `... = 30`. See current allowed values in the documentation. |
| `TARGET_COMPLETION_INTERVAL` | Serverless desired completion time: `... = '5 MINUTES'`; required for a serverless triggered task. This is a sizing objective, not a timeout or SLA. |
| `SERVERLESS_TASK_MIN_STATEMENT_SIZE` / `SERVERLESS_TASK_MAX_STATEMENT_SIZE` | Bound serverless sizing, for example `... = 'XSMALL'` and `... = 'LARGE'`; review cost and runtime. |
| `AFTER` | Define child predecessors: `AFTER load_orders, load_customers`. |
| `FINALIZE` | Attach a finalizer to the root: `FINALIZE = pipeline_root`; not an ordinary `AFTER` child. |
| `OVERLAP_POLICY` | Root graph run overlap: `NO_OVERLAP`, `ALLOW_CHILD_OVERLAP`, or `ALLOW_ALL_OVERLAP`. This controls overlapping **runs**, not whether siblings within a run can execute concurrently. |
| `TASK_AUTO_RETRY_ATTEMPTS` | Root graph automatic retries: `... = 2`; make retried steps safe. |
| `SUSPEND_TASK_AFTER_NUM_FAILURES` | Suspend a standalone task or root after consecutive qualifying failures: `... = 3`. Alert and investigate; it does not repair the cause. |
| `USER_TASK_TIMEOUT_MS` | Bound execution time, for example `... = 600000`; root and child scopes differ. |
| `ERROR_INTEGRATION` / `SUCCESS_INTEGRATION` | Use a preconfigured notification integration: `ERROR_INTEGRATION = task_error_notifications`. |
| `LOG_LEVEL` | Set event logging threshold: `LOG_LEVEL = 'INFO'`; configure an active event table as needed. |
| `CONFIG` | Graph configuration JSON on the root: `CONFIG = '{"environment":"test"}'`; tasks can retrieve it through Snowflake's graph configuration functions. |
| Session parameters | Set supported task session behavior, for example `TIMEZONE = 'UTC'`; `AUTOCOMMIT = FALSE` and `SEARCH_PATH` are not supported. |
| `EXECUTE AS USER` | Run on behalf of an explicitly authorized user: `EXECUTE AS USER service_user`; requires impersonation privileges and appropriate security review. |
| `WITH TAG` / `WITH CONTACT` | Attach governance metadata: `WITH TAG (cost_center = 'analytics')`, `WITH CONTACT (OWNER = data_owner)`; referenced objects must exist. |
| `COMMENT` | Describe the task: `COMMENT = 'Refresh order staging'`. |
| `AS` | Required task body: `AS CALL process_orders()` or `AS INSERT ...`. |

Other creation variants include `CREATE OR ALTER TASK`, `CREATE TASK ... CLONE`, and `DEFINE TASK` inside a DCM project; they have their own lifecycle rules. For execution, use `ALTER TASK ... RESUME/SUSPEND`, `EXECUTE TASK`, `SHOW TASKS`, and `DESCRIBE TASK`. `EXECUTE TASK` runs a standalone or root task manually; it does not automatically resume suspended children.

**Triggered example:** using the preceding lab's stream and procedure, create this *instead of* the scheduled task, not as a second independent consumer:

```sql
CREATE TASK lab_trigger_orders
  TARGET_COMPLETION_INTERVAL = '5 MINUTES'
  WHEN SYSTEM$STREAM_HAS_DATA('lab_orders_stream')
AS CALL lab_process_orders(FALSE);
ALTER TASK lab_trigger_orders RESUME;
```

This serverless task has no schedule and needs serverless execution privileges. Stream-trigger eligibility and minimum intervals depend on the source; external-table streams are not supported as triggers. Suspend and drop it before lab cleanup. See [triggered tasks](https://docs.snowflake.com/en/user-guide/tasks-triggered).

### Stream types

| Type | Captures | Typical use |
| --- | --- | --- |
| Standard | inserts, updates, deletes (net changes) | mutable source tables |
| Append-only | inserts only | event tables; cheaper to process |
| Insert-only | inserts on external tables or Iceberg sources where supported | file-based sources |

### Task graph

```mermaid
flowchart LR
    ROOT["root task<br/>schedule 5 min"] --> A[load_orders]
    ROOT --> B[load_customers]
    A --> C["build_order_facts<br/>after both"]
    B --> C
    C --> D[publish_mart]
    ROOT -. "FINALIZE root; after graph completes or fails" .-> F["finalizer task<br/>alerts and cleanup"]
```

A finalizer belongs to the root, not to an ordinary child task. It runs after the other tasks complete or fail, not merely after `build_order_facts`; it does not start if the root run is skipped. Task graph dependencies do not create a transaction across tasks. Continue with the [Task Graph guide](Snowflake_task_graphs.md) for a runnable graph, failure/retry behavior, monitoring, and operating trade-offs.

## Dynamic Tables: Declarative Refresh

Dynamic tables let a developer define a query result and a freshness objective while Snowflake manages refresh behavior for supported query patterns. This can reduce custom scheduling and incremental SQL. It does not remove the need to inspect refresh history, lag, query support, cost, and lineage.

Choose a dynamic table when the transformation fits supported declarative semantics and the freshness target is more important than controlling every procedural step. Validate behavior under source changes and realistic volume before relying on it. See the [dynamic tables deep dive](Snowflake_dynamic_tables.md) for refresh modes, including `ADAPTIVE`.

## dbt and Airflow Boundaries

dbt is useful for versioned warehouse transformations, model dependencies, tests, documentation, and environment-aware deployment. Airflow or another orchestrator is useful when one workflow spans Snowflake and external systems, with cross-system dependencies, sensors, retries, or operational ownership. Snowflake tasks can complement these tools; avoid making two systems independently own the same schedule and retry semantics.

## Comparison

| Option | Prefer when | Watch for |
| --- | --- | --- |
| Streams and tasks | Explicit incremental steps and Snowflake-native scheduling fit the problem | Stream consumption, transaction semantics, task graph observability, external dependencies |
| Dynamic tables | Declarative SQL and target freshness are the primary contract | Supported query patterns, refresh mode, lag, and opaque operational assumptions |
| dbt | Transformation project needs code review, tests, lineage, docs, and deployment workflow | Scheduling and source ingestion may belong elsewhere |
| Airflow/external orchestrator | Workflow crosses systems or needs centralized orchestration controls | Extra infrastructure and ownership; avoid redundant retries and schedules |
| Full rebuild | Data volume and SLA make rebuilding simple and affordable | Runtime and cost may grow; rebuild must remain deterministic |

## Correctness Questions

```mermaid
flowchart TD
    A{Source rows are...} -->|immutable events| E[Append-only stream or insert-only MERGE]
    A -->|mutable records with key| M[Standard stream + MERGE with latest version]
    A -->|full snapshots| S[Compare snapshots or full rebuild]
    A -->|corrections and deletes| D[Handle METADATA$ACTION and delete markers explicitly]
```

- What uniquely identifies a logical record or change?
- Are source rows events, snapshots, or mutable records?
- How are deletes and corrections represented?
- What happens if a task fails after partially writing?
- Can a batch be replayed without changing the final answer?
- How are late records reflected in freshness and downstream consumers?

## Decision Checklist

Choose the simplest design that meets correctness, freshness, and recovery needs. Record why a native feature is preferable to a full rebuild or external orchestration, then define observability and a failure/replay exercise.