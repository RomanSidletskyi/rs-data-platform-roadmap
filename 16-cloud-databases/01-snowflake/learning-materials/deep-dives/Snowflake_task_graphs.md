# Snowflake Task Graphs: Build, Operate, and Recover

This guide is for readers familiar with Snowflake SQL, tasks, and basic transactions. After it, you should be able to build a root/child graph, test a failed branch, inspect run history, and explain what retries do **not** roll back. Read [incremental processing](04_incremental_processing.md) first for stream offsets and transaction boundaries.

## 1. Mental model

A task graph is a directed acyclic graph (DAG): a **root task** starts a run; **child tasks** use `AFTER` to name predecessors; an optional **finalizer** is associated with the root. The root can be scheduled, triggered by a supported stream, or manually executed. Sibling tasks can run in parallel; a child with multiple predecessors normally waits for all resumed predecessors to succeed.

```mermaid
flowchart LR
    R[Root: begin run] --> O[Load orders]
    R --> C[Load customers]
    O --> P[Publish after both]
    C --> P
    R -. "FINALIZE root: after graph ends" .-> F[Finalizer: inspect and clean up]
```

In the traditional root-task-based graph, all tasks must be in the same database/schema and owned by the same role. A finalizer has no children, is scheduled after other tasks finish or fail, and does not run when the root run is skipped. Snowflake also supports a separately declared [TASK GRAPH object](https://docs.snowflake.com/en/user-guide/task-graph-object); this guide uses the root-task-based form.

**Critical boundary:** Dependencies coordinate execution, not a distributed transaction. If `load_orders` commits and `load_customers` fails, the first commit remains. A graph retry does not rewind a stream already consumed by a successful task. For stream-specific recovery, use durable batches or an atomic transaction as described in [incremental processing](04_incremental_processing.md#when-processing-cannot-fit-in-one-transaction).

## 2. Runnable failure and retry lab

The lab demonstrates orchestration, not a production pipeline. It writes one row per completed step to an audit table; it does not ingest customer data. Use a disposable database/schema, a small existing warehouse called `lab_wh` (replace that name in **every** task if different), and a role with `CREATE TABLE`, `CREATE PROCEDURE`, `CREATE TASK`, parent database/schema access, warehouse `USAGE`, and global `EXECUTE TASK`. The same role must own all graph tasks and have privileges on the tables and procedure. Grant privileges through an administrator where required; do not use administrator access as a default.

Task execution and warehouse use incur charges. Use an auto-suspending warehouse, leave the root suspended for manual testing, and remove the named lab objects afterward. Create objects only in an empty scratch schema: these statements do not overwrite existing objects. No concurrent lab runs or control-table changes during a run.

### Create the audit and failure switch

```sql
CREATE TABLE lab_graph_events (step VARCHAR, recorded_at TIMESTAMP_LTZ);
CREATE TABLE lab_graph_control (fail_customers BOOLEAN);
INSERT INTO lab_graph_control VALUES (TRUE);

CREATE PROCEDURE lab_graph_customers_proc()
RETURNS VARCHAR
LANGUAGE SQL
AS
$$
DECLARE
  should_fail BOOLEAN;
  test_failure EXCEPTION (-20002, 'Customer step intentionally failed');
BEGIN
  SELECT fail_customers INTO :should_fail FROM lab_graph_control;
  IF (should_fail) THEN
    RAISE test_failure;
  END IF;
  INSERT INTO lab_graph_events VALUES ('customers', CURRENT_TIMESTAMP());
  RETURN 'customers complete';
END;
$$;
```

The control table deliberately has one row. The failure happens before the customer write; real jobs may fail **after** committing a side effect, which requires idempotency and reconciliation.

### Create root, branches, join, and finalizer

```sql
CREATE TASK lab_graph_root
  WAREHOUSE = lab_wh
  SCHEDULE = '60 MINUTE'
  TASK_AUTO_RETRY_ATTEMPTS = 0
  SUSPEND_TASK_AFTER_NUM_FAILURES = 3
AS INSERT INTO lab_graph_events VALUES ('root', CURRENT_TIMESTAMP());

CREATE TASK lab_graph_orders
  WAREHOUSE = lab_wh
  AFTER lab_graph_root
AS INSERT INTO lab_graph_events VALUES ('orders', CURRENT_TIMESTAMP());

CREATE TASK lab_graph_customers
  WAREHOUSE = lab_wh
  AFTER lab_graph_root
AS CALL lab_graph_customers_proc();

CREATE TASK lab_graph_publish
  WAREHOUSE = lab_wh
  AFTER lab_graph_orders, lab_graph_customers
AS INSERT INTO lab_graph_events VALUES ('publish', CURRENT_TIMESTAMP());

CREATE TASK lab_graph_finalizer
  WAREHOUSE = lab_wh
  FINALIZE = lab_graph_root
AS INSERT INTO lab_graph_events VALUES ('finalizer', CURRENT_TIMESTAMP());
```

All tasks start suspended. Resume the children and finalizer, but **do not resume the root**: manual execution can run a suspended root, avoiding a recurring schedule during the lab.

```sql
ALTER TASK lab_graph_orders RESUME;
ALTER TASK lab_graph_customers RESUME;
ALTER TASK lab_graph_publish RESUME;
ALTER TASK lab_graph_finalizer RESUME;

SELECT * FROM TABLE(INFORMATION_SCHEMA.TASK_DEPENDENTS('lab_graph_root'));
EXECUTE TASK lab_graph_root AWAIT; -- expected error: customer step fails
```

`AWAIT` waits for the graph, including the finalizer and automatic retries. The failed run should have committed `root`, `orders`, and `finalizer`; `customers` and `publish` should be absent. Sibling order is not guaranteed. The finalizer's presence does **not** mean the graph succeeded.

```sql
SELECT step, COUNT(*) AS writes
FROM lab_graph_events
GROUP BY step ORDER BY step;

SELECT name, state, scheduled_time, completed_time, query_id, error_message
FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY(RESULT_LIMIT => 1000))
WHERE database_name = CURRENT_DATABASE()
  AND schema_name = CURRENT_SCHEMA()
  AND name IN ('LAB_GRAPH_ROOT', 'LAB_GRAPH_ORDERS', 'LAB_GRAPH_CUSTOMERS',
               'LAB_GRAPH_PUBLISH', 'LAB_GRAPH_FINALIZER')
ORDER BY scheduled_time;
```

The history function includes scheduled/running entries and has a seven-day window and a result limit; in busy environments filter by root ID or graph run group in the function arguments to avoid missing rows. Without advanced branching, a downstream task blocked by failure might not appear in history at all. The owner or a role with the necessary monitoring privileges can inspect task details in Snowsight.

### Repair and retry the failed graph run

```sql
UPDATE lab_graph_control SET fail_customers = FALSE;
EXECUTE TASK lab_graph_root RETRY LAST;
```

`RETRY LAST` schedules asynchronously. Wait for the retry and finalizer to finish in Snowsight or `TASK_HISTORY` before checking:

```sql
SELECT step, COUNT(*) AS writes
FROM lab_graph_events
GROUP BY step ORDER BY step;
```

After a successful retry, expect one `root`, one `orders`, one `customers`, and one `publish` row in this isolated lab. The finalizer can execute again; do not use its count as a success indicator. The retry starts at failed/canceled tasks and then schedules eligible descendants; already successful work is not rolled back. It shares a graph run group with the failed attempt. `RETRY LAST` requires a failed or canceled latest run, an unchanged graph definition, and an eligible recent attempt. To retry an older eligible run, use `EXECUTE TASK lab_graph_root RETRY GRAPH RUN GROUP '<group_id>'`. See [EXECUTE TASK](https://docs.snowflake.com/en/sql-reference/sql/execute-task) for current restrictions.

If a later automatic or manual run has started, `RETRY LAST` may refer to a different run. Use the run group ID and verify history. An ordinary new scheduled/manual run starts at the root; it is not the same operation as retrying the failed graph run.

### Optional schedule and cleanup

Only after testing, resume the root to enable its hourly schedule. Suspend it when finished; suspending does not cancel a run already in progress. Wait for active runs to finish before cleanup.

```sql
-- Optional: ALTER TASK lab_graph_root RESUME;
ALTER TASK lab_graph_root SUSPEND;
DROP TASK lab_graph_finalizer;
DROP TASK lab_graph_publish;
DROP TASK lab_graph_customers;
DROP TASK lab_graph_orders;
DROP TASK lab_graph_root;
DROP PROCEDURE lab_graph_customers_proc();
DROP TABLE lab_graph_control;
DROP TABLE lab_graph_events;
```

This lab has been checked against documentation, not run in a live Snowflake account. Validate syntax, privileges, results, and cost in your own scratch environment.

## 3. Failure, skips, and branching

| Situation | Default behavior | Operational consequence |
| --- | --- | --- |
| A child fails | Graph run fails; dependent tasks normally are not scheduled | Earlier commits remain; inspect failed task and durable state before retry. |
| A predecessor is suspended | It is skipped; a join can run when at least one predecessor is resumed and all resumed predecessors succeed | `AFTER a, b` alone is not a guarantee both datasets refreshed. Monitor task state and data readiness. |
| Root is skipped | Children and finalizer do not start | Use external monitoring for missed runs; finalizer alone cannot alert on every missed schedule. |
| Finalizer runs | Runs after other tasks complete or fail | Inspect outcome before cleanup; do not delete recovery data or assume success. |
| Retries are enabled | Failed work is retried according to graph policy | Side effects may repeat. Make writes and notifications idempotent and preserve the batch identity. |

For alternate branches, Snowflake supports `SYSTEM$PREDECESSORS_STATE` and `SYSTEM$TASK_COMPLETION_STATE` in a child task's `WHEN`. For example, a child with `AFTER load_orders, load_customers WHEN SYSTEM$PREDECESSORS_STATE('AT_LEAST_ONE_FAILED')` can handle failures after resumed predecessors reach terminal states. Advanced branching changes graph-wide scheduling and history behavior; skipped tasks appear in history, and retry can reevaluate downstream conditions and rerun previously successful tasks. Verify the [branching and retry rules](https://docs.snowflake.com/en/user-guide/tasks-graphs) before adopting it.

### A realistic trap: treating task success as data readiness

**Context:** Publish a report only when both orders and customers for the same batch are complete.

**Bad approach:** Depend on two child tasks with `AFTER`, assume a successful graph implies both datasets are complete, and allow either child to be suspended.

**Why bad:** A suspended predecessor is excluded; the join can run after the remaining resumed predecessor succeeds. Separate commits and late/missing input can also leave mismatched batches.

**Good approach:** Keep required children enabled, check each branch's durable batch manifest and data-quality state, and publish only the **same complete batch**. Fail or alert on missing prerequisites. Make publication idempotent.

**Trade-offs:** Manifest storage and checks add complexity and potentially latency, but expose a contract that scheduler state alone cannot establish.

**Verification:** Suspend one branch, fail the other, and supply mismatched batch IDs in separate tests. In all three cases verify publication is blocked and an operator can identify the missing prerequisite.

> **Architecture insight:** A dependency orders task execution; a durable readiness contract proves the data is safe to publish.

## 4. Scheduling, concurrency, and cost

- **Scheduled versus triggered:** A scheduled root with `WHEN` evaluates at scheduled times. A triggered root uses a supported stream condition without a schedule; serverless triggered tasks require `TARGET_COMPLETION_INTERVAL`. Trigger conditions can have false positives and are not an exactly-once contract.
- **Overlap:** `NO_OVERLAP` prevents concurrent graph **runs**, but independent sibling tasks within a run can still run concurrently. If a run exceeds the interval, scheduled runs can be skipped. `ALLOW_CHILD_OVERLAP` permits a new run while children of a prior run are active, but not overlapping root tasks. `ALLOW_ALL_OVERLAP` also permits overlapping roots. Enable overlap only after proving shared targets, stream consumption, batch identity and side effects are safe.
- **Compute:** User-managed warehouses share capacity and can queue parallel branches; serverless tasks use managed compute and incur their own charges. A target completion interval is an objective, not a hard deadline; configure timeouts separately.
- **Timeout and suspension:** Root timeout applies to the graph, and child/finalizer timeout applies to that task; consult the current precedence rules. Automatic suspension after repeated qualifying failures limits repeated costs but can leave streams at risk of staleness. Alert on suspension and age of unprocessed data.
- **Security:** Tasks run by default with the task owner role's privileges; `EXECUTE AS USER` changes the execution context and requires explicit authorization. Use least privilege for data, compute and notifications.
- **Change management:** Suspend the root before modifying the traditional graph. A current run may continue using its graph version; called procedure definitions are not included in that version. Review running work before changing a procedure or deployment.

## 5. Operations checklist

1. Define freshness, data completeness, batch identity, ownership, retention and recovery targets before choosing a schedule.
2. Verify root and required child states, dependency graph, task owner privileges, compute, timeout and retry configuration.
3. Monitor task and graph history, duration/queueing, failure and suspension, stream staleness, batch backlog and cost. Configure notification integrations and test delivery.
4. On failure, identify the graph run group and committed side effects. Preserve recovery data; repair the cause and retry the intended run only when its eligibility and idempotency are clear.
5. Test a failed branch, a suspended branch, an overlapping run and an uncertain acknowledgement; verify publication, duplicate handling, alerts and cleanup.

**Official references:** [Task graphs](https://docs.snowflake.com/en/user-guide/tasks-graphs), [CREATE TASK](https://docs.snowflake.com/en/sql-reference/sql/create-task), [EXECUTE TASK](https://docs.snowflake.com/en/sql-reference/sql/execute-task), [TASK_HISTORY](https://docs.snowflake.com/en/sql-reference/functions/task_history), [triggered tasks](https://docs.snowflake.com/en/user-guide/tasks-triggered), and [task notifications](https://docs.snowflake.com/en/user-guide/tasks-errors).
