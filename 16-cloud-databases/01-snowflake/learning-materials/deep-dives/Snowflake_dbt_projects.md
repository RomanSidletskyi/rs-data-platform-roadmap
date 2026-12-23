# dbt Projects on Snowflake: Build, Deploy, Orchestrate, and Operate

Documentation reviewed: 2026-12-23. The SQL, CLI, and provider examples are a cookbook, not evidence that a deployment has already run in your account. Verify feature availability, supported versions, account policies, and costs in a disposable environment before enabling schedules.

Start with the [account-only lab](#2-lab-the-orders-project-from-zero) and [the replay drills](#3-prove-late-corrections-replay-and-failure). For production, first set up the [shared publication foundation](#5-shared-production-foundation-release-build-and-publish), then choose [Tasks](#6-production-recipe-1-snowflake-tasks-and-full-ci) or [Airflow](#8-production-recipe-3-airflow-orchestrates-snowflake-runs-dbt) as the sole writer. [Slim CI](#7-production-recipe-2-github-actions-oidc-and-slim-ci) is optional and works with either scheduler. See [monitoring and recovery](#9-monitoring-slos-alerting-and-recovery) and the [cost model](#10-cost-model-and-performance-decisions) before rollout.

## 1. Mental model and architecture choices

```text
Git commit -> Workspace (development) or CI checkout
             -> deploy files -> Snowflake DBT PROJECT / versions/live
             -> EXECUTE DBT PROJECT -> compiled SQL -> warehouse -> models/tests
                                    -> query-scoped logs and artifacts

Snowpipe -> raw -> verified delivery / reconciliation -> V_ORDERS_RELEASED
          -> frozen transform input -> staging -> current order fact
          -> candidate daily revenue -> tests -> BI publication
```

`DBT PROJECT` is a schema-level object. Its one mutable version, `live`, holds the deployed files, not a series of Git commits and not the resulting tables. Workspaces are an authoring and execution surface; Git is the source of truth for releases. Deployment copies files. After a commit or workspace edit, deploy again to update `live`. A successful deploy, a successful `build`, and an approved data publication are three distinct events.

| Mechanism | What you own | Good fit | Poor fit / trade-off |
| --- | --- | --- | --- |
| Snowflake-managed dbt Core | SQL, packages, configuration, CI, compute, operations | Snowflake-only transformations and established dbt packages | No arbitrary runner filesystem, flags, or outbound access; check the supported surface |
| Snowflake-managed dbt Fusion | Same lifecycle, with a different engine | Large DAG where parse/compile time is a measured bottleneck and dependencies are compatible | Migrate and benchmark; changing the engine does not make expensive model SQL cheap |
| External dbt Core | Runner, adapter, its credentials and dependencies, logs, artifacts | Multi-warehouse teams or unsupported commands, packages, or runtime features | More runner maintenance and artifact plumbing; model SQL still consumes Snowflake compute |
| dbt Platform | Separate managed product and agreement | Teams that want its particular collaboration, job, or governance features | Not included in Snowflake's native project; validate pricing, identity, and boundaries separately |
| Dynamic tables | Declarative SQL, supported refresh semantics, target lag | Continuously maintained relational dependency chain | Target lag is not a hard publication guarantee; not a replacement for a versioned test/release workflow |
| SQL + Tasks | SQL, task graph, tests and data release conventions | Small SQL workflows or tightly controlled DML | You assemble the model graph and testing conventions that dbt provides |

See [external dbt on Snowflake](../../../../12-dbt/learning-materials/10_dbt_with_snowflake_architecture.md), [external CI/orchestration](../../../../12-dbt/learning-materials/11_dbt_orchestration_ci_cd.md), [Dynamic Tables](Snowflake_dynamic_tables.md), and [Task Graphs](Snowflake_task_graphs.md).

### 1.1 Compatibility and boundaries

```sql
SELECT SYSTEM$SUPPORTED_DBT_VERSIONS();
SHOW PARAMETERS LIKE 'DEFAULT_DBT_VERSION' IN ACCOUNT;
```

The examples pin Core `1.12.3`; use it only if listed in your account. `DBT_VERSION` on the object pins the managed runtime; a per-run override doesn't update that pin. The account default supplies the initial version for new, unpinned projects and Workspaces; changing it isn't a migration of existing objects. Verify package and adapter compatibility, compiled SQL, and correction/replay outcomes on isolated targets before changing engines. Use `profiles.yml` for external Core; native dbt prefers `dbt_projects_profiles.yml` when both files are present. `dbt docs serve` and dbt's `--project-dir`, `--profiles-dir`, and log-format flags aren't supported in native execution. Snowflake CLI deploy's `--profiles-dir` is a different option. Check the [version matrix](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-dbt-core-versions), [supported commands and flags](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-supported-commands), and [limitations](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-limitations).

## 2. Lab: the orders project from zero

### 2.1 Contract and setup

Use a training account, a named setup role, and names reserved for this lab. Do not reuse a shared database or warehouse. The admin substitutes `YOUR_LAB_USER` with the learner's existing user; use that user's normal interactive authentication. No public stage, cloud integration, service credential, package, or local dbt install is needed. The consumer contract is **current known orders**: one row per `order_id`, greatest producer `source_version` wins, UTC business dates, USD cents, and UPSERT only. Do not apply this example to deletes, multi-currency orders, or a changing time-zone contract without extending the models and tests.

Use a source whose history is append-only, whose releases are durable, and whose producer resends the same business values for the same key/version. The delivery identifier is evidence, not the business key. In production, a change to an already released event needs a **higher** source version; replacing an unreleased failed delivery can reuse its original event version.

```sql
USE ROLE USERADMIN;
CREATE ROLE ORDERS_LAB_ROLE;
GRANT ROLE ORDERS_LAB_ROLE TO USER YOUR_LAB_USER;
GRANT ROLE ORDERS_LAB_ROLE TO ROLE SYSADMIN;

USE ROLE SYSADMIN;
CREATE WAREHOUSE ORDERS_LAB_WH
  WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 60 AUTO_RESUME = TRUE INITIALLY_SUSPENDED = TRUE;
CREATE DATABASE ORDERS_LAB;
CREATE SCHEMA ORDERS_LAB.RAW;
CREATE SCHEMA ORDERS_LAB.DEV;
CREATE SCHEMA ORDERS_LAB.PROJECTS;
GRANT USAGE ON WAREHOUSE ORDERS_LAB_WH TO ROLE ORDERS_LAB_ROLE;
GRANT USAGE ON DATABASE ORDERS_LAB TO ROLE ORDERS_LAB_ROLE;
GRANT USAGE ON ALL SCHEMAS IN DATABASE ORDERS_LAB TO ROLE ORDERS_LAB_ROLE;
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA ORDERS_LAB.DEV TO ROLE ORDERS_LAB_ROLE;
GRANT CREATE DBT PROJECT ON SCHEMA ORDERS_LAB.PROJECTS TO ROLE ORDERS_LAB_ROLE;

USE WAREHOUSE ORDERS_LAB_WH;
CREATE TABLE ORDERS_LAB.RAW.DELIVERY (
  PAYLOAD VARIANT NOT NULL, SOURCE_FILE VARCHAR NOT NULL, BATCH_ID VARCHAR NOT NULL,
  RELEASED_AT TIMESTAMP_LTZ
);
INSERT INTO ORDERS_LAB.RAW.DELIVERY
SELECT PARSE_JSON(column1), column2, column3,
       IFF(column4, CURRENT_TIMESTAMP(), NULL)
FROM VALUES
  ('{"order_id":"O-101","source_version":1,"operation":"UPSERT","event_time":"2026-12-21T14:30:00Z","amount":100}',
   'orders/b01/a.json', 'b01', TRUE),
  ('{"order_id":"O-102","source_version":1,"operation":"UPSERT","event_time":"2026-12-22T10:00:00Z","amount":50}',
   'orders/b02/a.json', 'b02', TRUE),
  ('{"order_id":"O-103","source_version":1,"operation":"UPSERT","event_time":"2026-12-21T14:30:00Z","amount":999}',
   'orders/partial/a.json', 'partial', FALSE);

CREATE VIEW ORDERS_LAB.RAW.V_ORDERS_INPUT AS
SELECT PAYLOAD, SOURCE_FILE, BATCH_ID, RELEASED_AT
FROM ORDERS_LAB.RAW.DELIVERY
WHERE RELEASED_AT IS NOT NULL;
GRANT SELECT ON VIEW ORDERS_LAB.RAW.V_ORDERS_INPUT TO ROLE ORDERS_LAB_ROLE;
```

`SYSADMIN` owns the fixture; the learner can read only the released view. The NULL release time simulates an incomplete batch. In production the timestamp comes from the actual release ledger, not the load timestamp or a producer field. The independent BI role in §5 restricts access to the published result; the lab role can inspect candidate relations.

### 2.2 Project files

Create these files at the root of a new Snowsight workspace named `orders-dev`. For CLI practice, put the same files in a local `orders` directory. Do not create a second `dbt_project.yml` under the project root.

```text
orders/
  dbt_project.yml
  dbt_projects_profiles.yml
  env.yml
  models/
    sources.yml
    stg_orders.sql
    fct_orders.sql
    mart_daily_revenue.sql
    quality.yml
  tests/
    valid_order_events.sql
    no_conflicting_versions.sql
    revenue_reconciles.sql
```

`dbt_project.yml`

```yaml
name: orders
version: '1.0.0'
config-version: 2
profile: orders
model-paths: [models]
test-paths: [tests]
```

`dbt_projects_profiles.yml`

```yaml
orders:
  target: dev
  outputs:
    dev: &snowflake
      type: snowflake
      account: '_'
      user: '_'
      role: "{{ env_var('DBT_EXEC_ROLE') }}"
      warehouse: "{{ env_var('DBT_EXEC_WH') }}"
      database: ORDERS_LAB
      schema: DEV
      threads: 2
    prod:
      <<: *snowflake
      database: ORDERS_PROD
      schema: BUILD
    ci:
      <<: *snowflake
      database: ORDERS_CI
      schema: "{{ env_var('DBT_CI_SCHEMA', 'NO_CI_SCHEMA') }}"
    ci_slim:
      <<: *snowflake
      database: ORDERS_CI
      schema: "{{ env_var('DBT_CI_SCHEMA', 'NO_CI_SCHEMA') }}"
    smoke:
      <<: *snowflake
      database: ORDERS_CI
      schema: SMOKE
```

`env.yml`

```yaml
env_config:
  default_environment: runtime
  environments:
    - name: runtime
      env:
        DBT_EXEC_ROLE: "{{ select CURRENT_ROLE() }}"
        DBT_EXEC_WH: "{{ select CURRENT_WAREHOUSE() }}"
```

`models/sources.yml`

```yaml
version: 2
sources:
  - name: delivery
    database: "{{ 'ORDERS_PROD' if target.name in ['prod', 'ci_slim'] else ('ORDERS_CI' if target.name in ['ci', 'smoke'] else 'ORDERS_LAB') }}"
    schema: "{{ 'OPS' if target.name in ['prod', 'ci_slim'] else 'RAW' }}"
    tables:
      - name: released_orders
        identifier: V_ORDERS_INPUT
        config:
          loaded_at_field: RELEASED_AT
          freshness:
            warn_after: {count: 2, period: hour}
            error_after: {count: 4, period: hour}
```

`models/stg_orders.sql`

```sql
{{ config(materialized='view', copy_grants=true) }}

select
    nullif(trim(payload:order_id::varchar), '') as order_id,
    try_to_decimal(payload:source_version::varchar, 38, 0) as source_version,
    payload:operation::varchar as operation,
    try_to_timestamp_ntz(payload:event_time::varchar, 'YYYY-MM-DD"T"HH24:MI:SS"Z"')::date as order_date,
    try_to_decimal(payload:amount::varchar, 18, 2) as amount,
    source_file,
    batch_id,
    released_at,
    payload:source_version::varchar as version_text,
    payload:event_time::varchar as event_time_text,
    payload:amount::varchar as amount_text
from {{ source('delivery', 'released_orders') }}
```

`models/fct_orders.sql`

```sql
{{ config(materialized='incremental', incremental_strategy='merge', unique_key='order_id', copy_grants=true) }}

with latest as (
    select order_id, source_version, order_date, amount, source_file, batch_id, released_at
    from {{ ref('stg_orders') }}
    qualify row_number() over (
        partition by order_id
        order by source_version desc, released_at asc, batch_id asc, source_file asc
    ) = 1
)
select src.*
from latest src
{% if is_incremental() %}
left join {{ this }} dst on src.order_id = dst.order_id
where dst.order_id is null or src.source_version > dst.source_version
{% endif %}
```

`models/mart_daily_revenue.sql`

```sql
{{ config(materialized='table', copy_grants=true) }}

select order_date as business_date, sum(amount) as revenue, count(*) as order_count
from {{ ref('fct_orders') }}
group by order_date
```

`models/quality.yml`

```yaml
version: 2
models:
  - name: fct_orders
    description: Latest accepted UPSERT per order.
    columns:
      - name: order_id
        data_tests: [not_null, unique]
      - name: order_date
        data_tests: [not_null]
      - name: amount
        data_tests: [not_null]
  - name: mart_daily_revenue
    description: Candidate current revenue per UTC business date.
    columns:
      - name: business_date
        data_tests: [not_null, unique]
```

`tests/valid_order_events.sql`

```sql
select order_id, batch_id, source_file, version_text, event_time_text, amount_text
from {{ ref('stg_orders') }}
where order_id is null
   or source_version is null or source_version < 1
   or not regexp_like(coalesce(version_text, ''), '[0-9]+')
   or coalesce(operation, '') <> 'UPSERT'
   or order_date is null
   or not regexp_like(coalesce(event_time_text, ''), '[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z')
   or amount is null or amount < 0
   or not regexp_like(coalesce(amount_text, ''), '[0-9]+([.][0-9]{1,2})?')
   or source_file is null or batch_id is null or released_at is null
```

`tests/no_conflicting_versions.sql`

```sql
select order_id, source_version
from {{ ref('stg_orders') }}
group by order_id, source_version
having min(order_date) <> max(order_date) or min(amount) <> max(amount)
```

`tests/revenue_reconciles.sql`

```sql
with expected as (
    select order_date as business_date, sum(amount) as revenue, count(*) as order_count
    from {{ ref('fct_orders') }}
    group by order_date
)
select coalesce(e.business_date, m.business_date) as business_date
from expected e
full outer join {{ ref('mart_daily_revenue') }} m on m.business_date = e.business_date
where e.business_date is null or m.business_date is null
   or e.revenue is distinct from m.revenue or e.order_count is distinct from m.order_count
```

Data tests return violating rows. Separate the malformed-input test (including numeric formats before rounding) from the conflicting-version test. The lab accepts second-precision UTC `event_time` with a literal `Z`; parsing into `TIMESTAMP_NTZ` with that explicit format preserves UTC wall time regardless of session zone. Extend parsing and tests together if the producer emits offsets or fractions. Only order date and amount define the business result in this model; extend the conflict test when you add attributes that must not conflict. `dbt build` builds and tests in DAG order; a failing upstream test blocks dependent builds. The transactional publication gate in §5 does not depend on dbt rolling back prior statements.

### 2.3 Run in Workspaces and deploy with SQL

In the `orders-dev` workspace, open the dbt run pane, choose `ORDERS_LAB_ROLE` and `ORDERS_LAB_WH`, select the project root and `runtime` environment, then run `build --target dev`. For a nested workspace root use `PROJECT_ROOT` on the SQL Workspace execution and the matching directory on deploy. The workspace owner can also run the following from a worksheet:

```sql
USE ROLE ORDERS_LAB_ROLE;
USE SECONDARY ROLES NONE;
USE WAREHOUSE ORDERS_LAB_WH;
EXECUTE DBT PROJECT FROM WORKSPACE USER$.PUBLIC."orders-dev"
  ARGS = 'build --target dev'
  DBT_VERSION = '1.12.3'
  ENVIRONMENT = 'runtime';

CREATE DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT
  FROM 'snow://workspace/user$.public."orders-dev"/versions/live'
  DBT_VERSION = '1.12.3'
  DEFAULT_TARGET = 'dev'
  DEFAULT_ENVIRONMENT = 'runtime'
  AUTO_COMPILE = FALSE
  DEFAULT_WRITEBACK = FALSE;

-- Use this for subsequent edits, not CREATE OR REPLACE.
-- ALTER DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT
--   DEPLOY FROM 'snow://workspace/user$.public."orders-dev"/versions/live';

DESCRIBE DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT;
EXECUTE DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT ARGS = 'build --target dev';
SELECT * FROM ORDERS_LAB.DEV.MART_DAILY_REVENUE ORDER BY BUSINESS_DATE;
```

Expected: `2026-12-21 | 100.00 | 1`, `2026-12-22 | 50.00 | 1`; `O-103` must be absent. Save the `EXECUTE` query ID in Query History. Successful SQL returns a row with stdout; failed execution raises an error, not a row with `SUCCESS = FALSE`.

| Command | What it proves | What it does not prove |
| --- | --- | --- |
| `compile --target dev` | dbt can render and compile in that target; macros may query Snowflake | No model build or data-test pass |
| `run --select stg_orders+` | Selected models, including descendants, materialize | No dbt data-test pass |
| `test --select fct_orders` | Selected tests run against existing relations | Relations were built from this code or the right batch |
| `build --target dev` | Selected resources and tests execute in dependency order | All writes roll back on a later failure, or BI was published |
| `source freshness --target dev` | Source release age against configured thresholds; writes `sources.json` | Expected deliveries arrived, or the revenue mart reflects them |

The default `AUTO_COMPILE = TRUE` compiles at deployment and installs dependencies first if an EAI is configured. `FALSE` is useful when CI immediately builds and deployment is performed by a separate role. `DEFAULT_WRITEBACK` defaults to `TRUE`; individual object executions can override it with `WRITEBACK`. Turning it off keeps target/log changes out of `live` but leaves query-scoped results available subject to retention. Neither choice makes model writes safe to run concurrently.

### 2.4 CLI route

Install a [supported Snowflake CLI](https://docs.snowflake.com/en/developer-guide/snowflake-cli/installation/installation) with the flags below (`3.36.0` is the reference release for this guide; confirm flags with `snow dbt deploy --help`). Configure a local named connection `orders_lab` with your account, interactive authenticator, role, and warehouse. For example, use the following in a local `config.toml` if your account uses browser SSO; otherwise substitute the [approved connection settings](https://docs.snowflake.com/en/developer-guide/snowflake-cli/connecting/configure-connections). Do not commit credentials.

```toml
[connections.orders_lab]
account = "myorg-myaccount"
user = "YOUR_LAB_USER"
authenticator = "externalbrowser"
role = "ORDERS_LAB_ROLE"
warehouse = "ORDERS_LAB_WH"
database = "ORDERS_LAB"
schema = "PROJECTS"
```

From the directory containing `orders/`:

```bash
snow connection test -c orders_lab
snow dbt deploy ORDERS_LAB.PROJECTS.ORDERS_DBT_CLI -c orders_lab \
  --source ./orders --dbt-version 1.12.3 --default-target dev \
  --default-env runtime --no-auto-compile --no-default-writeback
snow dbt execute -c orders_lab ORDERS_LAB.PROJECTS.ORDERS_DBT_CLI build --target dev
```

`--source` is the project directory, not the Git root unless they are the same. `snow dbt deploy` uploads to a temporary internal stage in the destination schema; [Snowflake requires `CREATE STAGE` only for permanent stages](https://docs.snowflake.com/en/sql-reference/sql/create-stage#access-control-requirements). A pre-existing named stage or a Git repository stage can also be the source of SQL deploy, with the appropriate read grant. Ship only project files and any deliberately bundled packages; from CLI 3.35.0, use `--exclude` or `--exclude-gitignore` to leave out local build/log directories. Do not deploy from mutable Workspace edits or a moving branch for a production release: use the exact reviewed checkout and record its SHA. Never treat `--force` as routine deployment: it recreates the object and can erase run history. These CLI examples use synchronous execution; an asynchronous submission alone is not a successful build.

## 3. Prove late corrections, replay, and failure

### 3.1 Late release changes two dates

In the fixture owner's worksheet insert a correction, an exact business duplicate, and an older arrival. Keep the same batch IDs and paths when reviewing the behavior; production files are immutable and equivalent replay may have a different delivery ID.

```sql
USE ROLE SYSADMIN;
USE WAREHOUSE ORDERS_LAB_WH;
INSERT INTO ORDERS_LAB.RAW.DELIVERY
SELECT PARSE_JSON(column1), column2, column3, CURRENT_TIMESTAMP()
FROM VALUES
  ('{"order_id":"O-101","source_version":2,"operation":"UPSERT","event_time":"2026-12-22T14:30:00Z","amount":120}',
   'orders/b03/a.json', 'b03', TRUE),
  ('{"order_id":"O-101","source_version":2,"operation":"UPSERT","event_time":"2026-12-22T14:30:00Z","amount":120}',
   'orders/b03/b.json', 'b03', TRUE),
  ('{"order_id":"O-101","source_version":1,"operation":"UPSERT","event_time":"2026-12-21T14:30:00Z","amount":100}',
   'orders/b04/a.json', 'b04', TRUE);

USE ROLE ORDERS_LAB_ROLE;
EXECUTE DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT ARGS = 'build --target dev';
EXECUTE DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT ARGS = 'build --target dev';
SELECT ORDER_ID, SOURCE_VERSION, ORDER_DATE, AMOUNT, BATCH_ID
FROM ORDERS_LAB.DEV.FCT_ORDERS ORDER BY ORDER_ID;
SELECT D.BUSINESS_DATE, COALESCE(M.REVENUE, 0) AS REVENUE, COALESCE(M.ORDER_COUNT, 0) AS ORDERS
FROM (SELECT column1::date AS BUSINESS_DATE FROM VALUES ('2026-12-21'), ('2026-12-22')) D
LEFT JOIN ORDERS_LAB.DEV.MART_DAILY_REVENUE M USING (BUSINESS_DATE)
ORDER BY D.BUSINESS_DATE;
```

After both builds: `O-101` is version `2`, `120.00`, `b03`, with lineage to `orders/b03/a.json`; `O-102` is still version `1`, `50.00`; no `O-103`. The date-spine query returns Monday `0.00 | 0`, Tuesday `170.00 | 2`. The sparse mart has **no physical Monday row**. Build a date spine explicitly if BI requires zero rows represented as actual records.

**Context:** A daily mart must change when a correction for a prior day arrives. **Trap:** `order_date > (select max(order_date) from fact)` is not a change cursor. **Why bad:** the predicate can skip an accepted correction, and recalculating only the corrected *new* date leaves the old aggregate stale. **Good:** decide winners by source version, then recompute the small mart from the current-state fact. **Trade-off:** the incremental `MERGE` limits writes, but this lab still scans/ranks retained event history. It is not a bounded incremental scan. **Verification:** use the date move above plus an out-of-order lower version and an identical replay. **Design insight:** an incremental fact and an incremental aggregate are separate decisions.

For larger volumes, bound work by **durably enumerated, unprocessed releases**, not `max(event_time)` or a timestamp-only cursor. Read the keys in those batches, compare candidates with the current fact, and persist the prior and new business dates in a change ledger before losing the old values. Recompute *all* current facts on the union of affected dates. Delete or explicitly zero a date even if no orders remain. Advance the consumption checkpoint only with successful publication (or a durable recovery protocol); preserve older pending batches and duplicate windows. A plain `MERGE` from a grouped query cannot delete a date missing from that query.

Here is the bounded aggregate step in a **dev-only** exercise after the v2 build. In a real implementation, `AFFECTED_DATES` comes from old/new values persisted for the pending run; do not hardcode affected days or derive them by subtracting an arbitrary lookback. The target starts with the v1 aggregate; the fact is already at v2. Both the delete and recompute use the same affected dates including dates that will not generate rows.

```sql
USE ROLE ORDERS_LAB_ROLE;
USE WAREHOUSE ORDERS_LAB_WH;
CREATE TEMP TABLE ORDERS_LAB.DEV.AFFECTED_DATES (BUSINESS_DATE DATE);
INSERT INTO ORDERS_LAB.DEV.AFFECTED_DATES VALUES ('2026-12-21'), ('2026-12-22');
CREATE TEMP TABLE ORDERS_LAB.DEV.SELECTIVE_MART
  (BUSINESS_DATE DATE, REVENUE NUMBER(38,2), ORDER_COUNT NUMBER);
INSERT INTO ORDERS_LAB.DEV.SELECTIVE_MART VALUES ('2026-12-21', 100, 1), ('2026-12-22', 50, 1);

INSERT OVERWRITE INTO ORDERS_LAB.DEV.SELECTIVE_MART AS M
USING (SELECT DISTINCT BUSINESS_DATE FROM ORDERS_LAB.DEV.AFFECTED_DATES) AS D
DELETING WHERE (M.BUSINESS_DATE IN (SELECT BUSINESS_DATE FROM D))
  (BUSINESS_DATE, REVENUE, ORDER_COUNT)
SELECT F.ORDER_DATE, SUM(F.AMOUNT), COUNT(*)
FROM ORDERS_LAB.DEV.FCT_ORDERS F
JOIN D ON D.BUSINESS_DATE = F.ORDER_DATE
GROUP BY F.ORDER_DATE;
SELECT * FROM ORDERS_LAB.DEV.SELECTIVE_MART ORDER BY BUSINESS_DATE;
```

Expect only Tuesday `170.00 | 2`. Run the same overwrite twice; expect the same result and no Monday row. The [conditional `INSERT OVERWRITE`](https://docs.snowflake.com/en/sql-reference/sql/insert) statement deletes matching target rows and inserts recomputed ones atomically, even when the inserted set lacks a deleted date. Check its availability; alternatively use explicit `DELETE` and `INSERT` in one scoped transaction. In production, integrate the date set, validated candidate, and consumption checkpoint with publication; the sample statement by itself doesn't implement those upstream state transitions. Keep the full recompute until measurement justifies that extra state.

### 3.2 Business-quality failure

As the fixture owner, add a second version `2` with a different amount. Run the build as the learner; it must fail `no_conflicting_versions`, even though all JSON is syntactically valid and the batch is released. Check the failing rows in the test log; do not lower severity or publish over the failure.

```sql
USE ROLE SYSADMIN;
INSERT INTO ORDERS_LAB.RAW.DELIVERY
SELECT PARSE_JSON('{"order_id":"O-101","source_version":2,"operation":"UPSERT","event_time":"2026-12-22T14:30:00Z","amount":121}'),
       'orders/conflict/a.json', 'fixture-conflict', CURRENT_TIMESTAMP();

USE ROLE ORDERS_LAB_ROLE;
EXECUTE DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT ARGS = 'build --target dev';
```

Reset **only the synthetic test row** before copying the fixture to CI:

```sql
USE ROLE SYSADMIN;
DELETE FROM ORDERS_LAB.RAW.DELIVERY WHERE BATCH_ID = 'fixture-conflict';
```

A real released conflict is a producer contract violation. Quarantine/adjudicate it with an audited decision, repair the canonical input, and rebuild as needed. Sending `v3` alone does not remove a `v2` conflict from a test of the full retained history.

## 4. Configuration, access, and package choices

| Control | Purpose and default | When to change it |
| --- | --- | --- |
| `DEFAULT_TARGET`, CLI `--default-target`, execution `--target` | Chooses profile output; when unset on the object the profile default is used | Separate model write destinations; always specify the target on operational paths |
| `DEFAULT_ENVIRONMENT`, `ENVIRONMENT` | Object default overrides the default in `env.yml`; execution override wins over both; `NO_ENV` disables environment selection | Separate runtime settings and dependency setup; not a security or target boundary |
| `ENV_VARS` / CLI `--env-vars` | Per-execution override; uppercase `DBT_` keys. CLI shell variables are opt-in (`--use-shell-env-vars`) and lower precedence | Set a specific CI schema or another narrow input; not a channel for raw secrets |
| dbt `--vars` | dbt project/Jinja variables, distinct from injected environment variables | Bounded and validated business settings; do not interpolate unchecked user input into SQL |
| `IMPORTS` | Mounts files under `./imports/<alias>`; does not activate `--state` | Slim CI, debugging, or a controlled recovery |
| `threads` | Maximum dbt model concurrency for one run | Tune against independent nodes, warehouse queueing and competing workloads; the sample uses two |
| `AUTO_COMPILE` / `WRITEBACK` | Deploy-time compile/deps vs execution-time artifact and package persistence | Separate deploy from execution; avoid writing shared `live` for routine runs |

`env.yml` values and secret resolution use the **outer** session/task role, before dbt evaluates the profile. A SQL env value must return one row, one `VARCHAR`. `USAGE` on the dbt object is not a grant to read source data, write to the target, or use a warehouse. It covers some file operations as well; do not treat it as a sandbox for untrusted code. The calling role must be able to use the profile role; both must allow the required operations. Our profiles deliberately use the calling role and warehouse to avoid ambiguity. Keep the object owner and the runtime role separate in production. Workload identity for CI → Snowflake, Git repository access, and Snowflake → dependency hosts are three different trust paths.

| Dependencies | Good fit | Cost / failure mode |
| --- | --- | --- |
| No packages, as in this lab | First build or a small project | Less reuse but no dependency network or token |
| Pin/lock, run `dbt deps` in trusted CI, deploy `dbt_packages/` with sources | Reproducible, reviewed artifact and no outbound requirement in Snowflake when packages are bundled | Runner must have matching tooling and access; verify the upload does not exclude `dbt_packages/` |
| Fetch in Snowflake through a narrowly scoped EAI | Packages installed from Workspaces or a Snowflake-managed build | Domain allowlist, private secret grants if needed, remote availability, and rotation |

Optional example for a public package. `dbt_utils` is not required by these orders models; pin a version compatible with the selected engine. Generate/review `package-lock.yml` with the chosen workflow.

```yaml
packages:
  - package: dbt-labs/dbt_utils
    version: 1.3.2
```

```sql
-- An administrator owns the network rule and integration; run deps as the lab object owner.
CREATE NETWORK RULE ORDERS_LAB.PROJECTS.DBT_HUB_EGRESS
  MODE = EGRESS TYPE = HOST_PORT
  VALUE_LIST = ('hub.getdbt.com', 'codeload.github.com');
CREATE EXTERNAL ACCESS INTEGRATION ORDERS_LAB_DBT_PACKAGES
  ALLOWED_NETWORK_RULES = (ORDERS_LAB.PROJECTS.DBT_HUB_EGRESS) ENABLED = TRUE;
GRANT USAGE ON INTEGRATION ORDERS_LAB_DBT_PACKAGES TO ROLE ORDERS_LAB_ROLE;

USE ROLE ORDERS_LAB_ROLE;
USE WAREHOUSE ORDERS_LAB_WH;
-- First deploy the project containing packages.yml, then:
EXECUTE DBT PROJECT ORDERS_LAB.PROJECTS.ORDERS_DBT
  ARGS = 'deps' EXTERNAL_ACCESS_INTEGRATIONS = (ORDERS_LAB_DBT_PACKAGES)
  WRITEBACK = TRUE;
```

If dependency installation is part of deploy, set the EAI on the project and enable auto-compile. To run explicit `deps`, set the EAI on that execution and enable writeback to retain packages. A later redeploy replaces the live files, so bundle or reinstall them consistently. Fusion can invoke `deps` implicitly when dependencies are absent. Private Git packages use a read-scoped token in a Snowflake secret, a Git host in the network rule, `READ` on that secret for the resolving role, secret allowlisting in the EAI, and an `env.yml` `secrets` reference to a `DBT_ENV_SECRET_` variable. Select that environment only when using the EAI and resolving the secret; do not put credentials in project files, CLI logs, compiled SQL, or CI artifacts. See [dependencies](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-dependencies) and [environment variables and private packages](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-environment-variables).

## 5. Shared production foundation: release, build, and publish

The three recipes below share this foundation. Names ending in `_PROD` here are **examples**; rehearse in an isolated account. Run each administrative step once, with the appropriate owner. A deployment connection is not a runtime connection.

### 5.1 Databases, roles, warehouse, and serving objects

| Role | Receives | Does not receive |
| --- | --- | --- |
| `ORDERS_DEPLOY` | Owns production and smoke dbt objects; can run smoke against synthetic CI data | No grants to build models or publish in production |
| `ORDERS_RUN` | Reads the release contract, owns builds and tasks, writes publication through the pipeline | No ownership of the dbt object or upstream Snowpipe/ledger |
| `ORDERS_CI_RUN` | Owns schemas it creates in the dedicated CI database, reads synthetic fixtures; optional restricted defer access | No production writes or production project `USAGE` |
| `ORDERS_MONITOR` | Project `MONITOR`, runtime warehouse usage, read-only evidence | No permission to execute/modify the project or publish |
| `ORDERS_BI` | `SELECT` on the serving view | No raw, build, or publication-table access |

```sql
USE ROLE SECURITYADMIN;
CREATE ROLE ORDERS_DEPLOY;
CREATE ROLE ORDERS_RUN;
CREATE ROLE ORDERS_CI_RUN;
CREATE ROLE ORDERS_MONITOR;
CREATE ROLE ORDERS_BI;
GRANT ROLE ORDERS_DEPLOY TO ROLE SYSADMIN;
GRANT ROLE ORDERS_RUN TO ROLE SYSADMIN;
GRANT ROLE ORDERS_CI_RUN TO ROLE SYSADMIN;
GRANT ROLE ORDERS_MONITOR TO ROLE SYSADMIN;
GRANT ROLE ORDERS_BI TO ROLE SYSADMIN;

USE ROLE SYSADMIN;
CREATE WAREHOUSE ORDERS_TRANSFORM_WH WAREHOUSE_SIZE = XSMALL
  AUTO_SUSPEND = 60 AUTO_RESUME = TRUE INITIALLY_SUSPENDED = TRUE;
CREATE WAREHOUSE ORDERS_CI_WH WAREHOUSE_SIZE = XSMALL
  AUTO_SUSPEND = 60 AUTO_RESUME = TRUE INITIALLY_SUSPENDED = TRUE;
CREATE DATABASE ORDERS_PROD;
CREATE SCHEMA ORDERS_PROD.PROJECTS;
CREATE SCHEMA ORDERS_PROD.OPS;
CREATE SCHEMA ORDERS_PROD.BUILD;
CREATE SCHEMA ORDERS_PROD.SERVING;
CREATE DATABASE ORDERS_CI;
CREATE SCHEMA ORDERS_CI.RAW;
CREATE SCHEMA ORDERS_CI.SMOKE;

USE WAREHOUSE ORDERS_CI_WH;
CREATE TABLE ORDERS_CI.RAW.FIXTURE AS SELECT * FROM ORDERS_LAB.RAW.V_ORDERS_INPUT;
CREATE VIEW ORDERS_CI.RAW.V_ORDERS_INPUT AS SELECT * FROM ORDERS_CI.RAW.FIXTURE;
CREATE TABLE ORDERS_PROD.OPS.INPUT_SNAPSHOT (
  PAYLOAD VARIANT NOT NULL, SOURCE_FILE VARCHAR NOT NULL, BATCH_ID VARCHAR NOT NULL,
  RELEASED_AT TIMESTAMP_LTZ NOT NULL
);
CREATE VIEW ORDERS_PROD.OPS.V_ORDERS_INPUT AS
  SELECT PAYLOAD, SOURCE_FILE, BATCH_ID, RELEASED_AT FROM ORDERS_PROD.OPS.INPUT_SNAPSHOT;
CREATE TABLE ORDERS_PROD.OPS.PUBLICATION_RUN (
  DBT_QUERY_ID VARCHAR NOT NULL, PUBLISHED_AT TIMESTAMP_LTZ NOT NULL, INPUT_ROWS NUMBER NOT NULL
);
CREATE TABLE ORDERS_PROD.OPS.PUBLICATION_BATCH (
  BATCH_ID VARCHAR NOT NULL, DBT_QUERY_ID VARCHAR NOT NULL,
  RELEASED_AT TIMESTAMP_LTZ NOT NULL, PUBLISHED_AT TIMESTAMP_LTZ NOT NULL
);
CREATE TABLE ORDERS_PROD.SERVING.DAILY_REVENUE (
  BUSINESS_DATE DATE NOT NULL, REVENUE NUMBER(38,2) NOT NULL, ORDER_COUNT NUMBER NOT NULL
);
CREATE VIEW ORDERS_PROD.SERVING.V_DAILY_REVENUE AS
SELECT BUSINESS_DATE, REVENUE, ORDER_COUNT FROM ORDERS_PROD.SERVING.DAILY_REVENUE;

USE ROLE SECURITYADMIN;
GRANT USAGE ON DATABASE ORDERS_PROD TO ROLE ORDERS_DEPLOY;
GRANT USAGE ON SCHEMA ORDERS_PROD.PROJECTS TO ROLE ORDERS_DEPLOY;
GRANT CREATE DBT PROJECT ON SCHEMA ORDERS_PROD.PROJECTS TO ROLE ORDERS_DEPLOY;
GRANT USAGE ON WAREHOUSE ORDERS_CI_WH TO ROLE ORDERS_DEPLOY;
GRANT USAGE ON DATABASE ORDERS_CI TO ROLE ORDERS_DEPLOY;
GRANT USAGE ON SCHEMA ORDERS_CI.RAW TO ROLE ORDERS_DEPLOY;
GRANT SELECT ON VIEW ORDERS_CI.RAW.V_ORDERS_INPUT TO ROLE ORDERS_DEPLOY;
GRANT USAGE ON SCHEMA ORDERS_CI.SMOKE TO ROLE ORDERS_DEPLOY;
GRANT CREATE DBT PROJECT, CREATE TABLE, CREATE VIEW ON SCHEMA ORDERS_CI.SMOKE TO ROLE ORDERS_DEPLOY;

GRANT USAGE ON DATABASE ORDERS_PROD TO ROLE ORDERS_RUN;
GRANT USAGE ON ALL SCHEMAS IN DATABASE ORDERS_PROD TO ROLE ORDERS_RUN;
GRANT USAGE ON WAREHOUSE ORDERS_TRANSFORM_WH TO ROLE ORDERS_RUN;
GRANT CREATE TABLE, CREATE VIEW ON SCHEMA ORDERS_PROD.BUILD TO ROLE ORDERS_RUN;
GRANT CREATE PROCEDURE ON SCHEMA ORDERS_PROD.OPS TO ROLE ORDERS_RUN;
GRANT CREATE TASK ON SCHEMA ORDERS_PROD.PROJECTS TO ROLE ORDERS_RUN;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE ORDERS_RUN;
GRANT INSERT, DELETE ON TABLE ORDERS_PROD.OPS.INPUT_SNAPSHOT TO ROLE ORDERS_RUN;
GRANT SELECT ON VIEW ORDERS_PROD.OPS.V_ORDERS_INPUT TO ROLE ORDERS_RUN;
GRANT SELECT, INSERT ON TABLE ORDERS_PROD.OPS.PUBLICATION_RUN TO ROLE ORDERS_RUN;
GRANT SELECT, INSERT ON TABLE ORDERS_PROD.OPS.PUBLICATION_BATCH TO ROLE ORDERS_RUN;
GRANT INSERT, DELETE ON TABLE ORDERS_PROD.SERVING.DAILY_REVENUE TO ROLE ORDERS_RUN;

GRANT USAGE, CREATE SCHEMA ON DATABASE ORDERS_CI TO ROLE ORDERS_CI_RUN;
GRANT USAGE ON SCHEMA ORDERS_CI.RAW TO ROLE ORDERS_CI_RUN;
GRANT SELECT ON VIEW ORDERS_CI.RAW.V_ORDERS_INPUT TO ROLE ORDERS_CI_RUN;
GRANT USAGE ON WAREHOUSE ORDERS_CI_WH TO ROLE ORDERS_CI_RUN;

GRANT USAGE ON WAREHOUSE ORDERS_TRANSFORM_WH TO ROLE ORDERS_MONITOR;
GRANT USAGE ON DATABASE ORDERS_PROD TO ROLE ORDERS_MONITOR;
GRANT USAGE ON SCHEMA ORDERS_PROD.PROJECTS TO ROLE ORDERS_MONITOR;
GRANT USAGE ON SCHEMA ORDERS_PROD.OPS TO ROLE ORDERS_MONITOR;
GRANT SELECT ON TABLE ORDERS_PROD.OPS.PUBLICATION_RUN TO ROLE ORDERS_MONITOR;
GRANT SELECT ON TABLE ORDERS_PROD.OPS.PUBLICATION_BATCH TO ROLE ORDERS_MONITOR;

GRANT USAGE ON DATABASE ORDERS_PROD TO ROLE ORDERS_BI;
GRANT USAGE ON SCHEMA ORDERS_PROD.SERVING TO ROLE ORDERS_BI;
GRANT SELECT ON VIEW ORDERS_PROD.SERVING.V_DAILY_REVENUE TO ROLE ORDERS_BI;
```

Give each human/service its designated role explicitly. BI readers also need usage on their own query warehouse. Don't assign CI roles to any user that can select another role with production write privileges. The production project and build schemas are separate so a deployer can own release files without owning the production fact.

### 5.2 Hook up the source and freeze a consistent input

Set up **one** feed. For rehearsal, the source is the lab view:

```sql
USE ROLE SYSADMIN;
CREATE VIEW ORDERS_PROD.OPS.V_ORDERS_FEED AS
SELECT PAYLOAD, SOURCE_FILE, BATCH_ID, RELEASED_AT FROM ORDERS_LAB.RAW.V_ORDERS_INPUT;
GRANT SELECT ON VIEW ORDERS_PROD.OPS.V_ORDERS_FEED TO ROLE ORDERS_RUN;
GRANT SELECT ON VIEW ORDERS_PROD.OPS.V_ORDERS_FEED TO ROLE ORDERS_MONITOR;
```

For actual Snowpipe, use the alternative below **instead**. The view owner must be authorized to use the ingestion database/schemas and select both relations from the [Snowpipe release barrier](ingestion/07_snowpipe_file_auto_ingest.md#62-tables-and-proceduretask-for-a-downstream-publication-barrier). If ingestion and transformation have different owners, have the ingestion owner publish this contract in a designated shared schema or authorize a narrow view owner. Do not grant the transformation role access to partially loaded raw rows. Before joining, verify one `BATCH_RELEASE` row per `('ORDERS', BATCH_ID)` and durable, non-null release timestamps. An empty delivery has no rows in this feed: track it separately in the delivery ledger rather than treating it as present data.

```sql
CREATE VIEW ORDERS_PROD.OPS.V_ORDERS_FEED AS
SELECT O.PAYLOAD, O.SOURCE_FILE, O.BATCH_ID, R.RELEASED_AT
FROM INGEST_DB.RAW.V_ORDERS_RELEASED O
JOIN INGEST_DB.OPERATIONS.BATCH_RELEASE R
  ON R.DATASET = 'ORDERS' AND R.BATCH_ID = O.BATCH_ID AND R.RELEASE_STATUS = 'RELEASED';
GRANT SELECT ON VIEW ORDERS_PROD.OPS.V_ORDERS_FEED TO ROLE ORDERS_RUN;
GRANT SELECT ON VIEW ORDERS_PROD.OPS.V_ORDERS_FEED TO ROLE ORDERS_MONITOR;
```

This adapter joins **release metadata**; it does not convert the producer payload. To run the guide through Snowpipe, publish the JSON shape from §2.1 or normalize your agreed producer contract in the adapter. For example, the [Azure delivery lab](ingestion/03_hands_on_azure_blob_delivery.md) emits `amount_cents` and a transport offset, not `amount`, `operation`, or `source_version`. Convert integer cents to a fixed-scale dollar amount only if USD is guaranteed; get the business operation and monotonically increasing per-order version from the producer. Do not use a file batch ID, timestamp, or Kafka offset as the business version. If the feed is truly immutable and insert-only, a separate adapter can explicitly map every order to `UPSERT` version `1`; that contract cannot carry corrections. The quality tests should reject unadapted input rather than silently publishing it.

Without a freeze, dbt's source tests and subsequent model queries can see different releases. Here one DML statement copies the retained feed into a stable input table per run. It is intentionally a **single-writer, full-history reference**. Ingest can keep releasing new batches; they wait for the next snapshot. Retain source history while this implementation is in use, including lower versions needed for conflict audits. For high-volume pipelines, replace the full copy with an explicitly bounded release ledger or a versioned input snapshot with retention; preserve the consistency and replay contract. Do not truncate released history without redesigning consumption and recovery.

### 5.3 Deploy a reviewed revision and grant runtime access

Create a connection `orders_deploy` with role `ORDERS_DEPLOY`, warehouse `ORDERS_CI_WH`, and approved authentication. Run from a clean Git checkout containing `orders/`. Bootstrap once using the production project name below; §7 automates this same deploy.

```bash
revision=$(git rev-parse HEAD)
snow dbt deploy ORDERS_PROD.PROJECTS.ORDERS_DBT -c orders_deploy \
  --source ./orders --git-commit "$revision" --dbt-version 1.12.3 \
  --default-target prod --default-env runtime --no-auto-compile --no-default-writeback
```

```sql
USE ROLE ORDERS_DEPLOY;
GRANT USAGE ON DBT PROJECT ORDERS_PROD.PROJECTS.ORDERS_DBT TO ROLE ORDERS_RUN;
GRANT MONITOR ON DBT PROJECT ORDERS_PROD.PROJECTS.ORDERS_DBT TO ROLE ORDERS_MONITOR;
```

Update the object in place. New deployments must not race with production builds or retries (details in §7). Perform authorization tests with secondary roles disabled: BI can select the serving view but not `BUILD`; deployer can deploy but cannot materialize the `prod` target; monitor can inspect but cannot execute; runtime can build but cannot `ALTER … DEPLOY`; CI writes only into its own database.

### 5.4 Shared runner and atomic publish

The simplest safe publication here is a **stable BI view over a serving table**, with candidate replacement and audit inserts in one DML transaction. No `CREATE OR REPLACE VIEW` inside that transaction: Snowflake DDL would implicitly commit. Consumers get the last committed result or the next complete result, not a half-published table. A serving-table overwrite is extra write/storage work, but keeps serving grants stable and avoids a separate publish-pointer/DDL recovery problem. For a very large mart, consider tested versioned tables with a controlled pointer switch; account for retention, grants and cutover failure separately.

`REQUIRED_BATCH` is a readiness gate, not a filter: a run processes **all released history present in the frozen input**, so historical retries cannot demote already published versions. A named batch not in the snapshot raises an error. Scheduled polling with no new batches returns `NO_NEW_RELEASES` without running dbt; this is not evidence that expected deliveries arrived. `FORCE_BUILD` requests a new build for a code release or audited repair even without new input. The history guard rejects disappearances of previously published nonempty batches; repair/removal needs an explicit procedure and reconciliation.

```sql
USE ROLE ORDERS_RUN;
USE WAREHOUSE ORDERS_TRANSFORM_WH;

CREATE PROCEDURE ORDERS_PROD.OPS.RUN_ORDERS(REQUIRED_BATCH VARCHAR, FORCE_BUILD BOOLEAN)
RETURNS VARCHAR
LANGUAGE SQL
EXECUTE AS CALLER
AS
$$
DECLARE
  missing_batch EXCEPTION (-20001, 'Required orders batch is not released in the snapshot');
  missing_history EXCEPTION (-20002, 'Previously published batch is missing from the source snapshot');
  empty_input EXCEPTION (-20003, 'Cannot force an orders build with no released input');
  input_rows NUMBER;
  pending_batches NUMBER;
  bad_batches NUMBER;
  dbt_query_id VARCHAR;
  published_at TIMESTAMP_LTZ;
BEGIN
  INSERT OVERWRITE INTO ORDERS_PROD.OPS.INPUT_SNAPSHOT (PAYLOAD, SOURCE_FILE, BATCH_ID, RELEASED_AT)
  SELECT PAYLOAD, SOURCE_FILE, BATCH_ID, RELEASED_AT FROM ORDERS_PROD.OPS.V_ORDERS_FEED;

  SELECT COUNT(*) INTO :input_rows FROM ORDERS_PROD.OPS.V_ORDERS_INPUT;

  IF (required_batch IS NOT NULL) THEN
    SELECT COUNT(*) INTO :bad_batches FROM ORDERS_PROD.OPS.V_ORDERS_INPUT WHERE BATCH_ID = :required_batch;
    IF (bad_batches = 0) THEN
      RAISE missing_batch;
    END IF;
  END IF;

  SELECT COUNT(*) INTO :bad_batches
  FROM ORDERS_PROD.OPS.PUBLICATION_BATCH P
  WHERE NOT EXISTS (SELECT 1 FROM ORDERS_PROD.OPS.V_ORDERS_INPUT I WHERE I.BATCH_ID = P.BATCH_ID);
  IF (bad_batches > 0) THEN
    RAISE missing_history;
  END IF;

  SELECT COUNT(DISTINCT I.BATCH_ID) INTO :pending_batches
  FROM ORDERS_PROD.OPS.V_ORDERS_INPUT I
  WHERE NOT EXISTS (SELECT 1 FROM ORDERS_PROD.OPS.PUBLICATION_BATCH P WHERE P.BATCH_ID = I.BATCH_ID);
  IF (pending_batches = 0 AND NOT force_build) THEN
    RETURN 'NO_NEW_RELEASES';
  END IF;
  IF (input_rows = 0) THEN
    RAISE empty_input;
  END IF;

  EXECUTE DBT PROJECT ORDERS_PROD.PROJECTS.ORDERS_DBT
    ARGS = 'build --target prod --target-path target_core_1_12_3' WRITEBACK = FALSE;
  dbt_query_id := SQLID;
  published_at := CURRENT_TIMESTAMP();

  BEGIN
    BEGIN TRANSACTION;
    INSERT OVERWRITE INTO ORDERS_PROD.SERVING.DAILY_REVENUE (BUSINESS_DATE, REVENUE, ORDER_COUNT)
    SELECT BUSINESS_DATE, REVENUE, ORDER_COUNT FROM ORDERS_PROD.BUILD.MART_DAILY_REVENUE;
    INSERT INTO ORDERS_PROD.OPS.PUBLICATION_RUN VALUES (:dbt_query_id, :published_at, :input_rows);
    INSERT INTO ORDERS_PROD.OPS.PUBLICATION_BATCH (BATCH_ID, DBT_QUERY_ID, RELEASED_AT, PUBLISHED_AT)
    SELECT I.BATCH_ID, :dbt_query_id, MIN(I.RELEASED_AT), :published_at
    FROM ORDERS_PROD.OPS.V_ORDERS_INPUT I
    WHERE NOT EXISTS (SELECT 1 FROM ORDERS_PROD.OPS.PUBLICATION_BATCH P WHERE P.BATCH_ID = I.BATCH_ID)
    GROUP BY I.BATCH_ID;
    COMMIT;
  EXCEPTION
    WHEN OTHER THEN
      ROLLBACK;
      RAISE;
  END;
  RETURN dbt_query_id;
END;
$$;
```

Call with `AUTOCOMMIT = TRUE` and **no enclosing transaction**. The freeze and the dbt build precede the publication transaction; a build error propagates and never reaches the publish block. `EXECUTE AS CALLER` is required for a procedure running native dbt. `SQLID` must be captured immediately after the execution, not after another SQL statement. `PUBLISHED_AT` records the publication attempt time immediately before commit work; use the transaction/commit evidence if your SLA measures visibility to the second.

Run this smoke test with both schedulers stopped and no in-flight writer:

```sql
USE ROLE ORDERS_RUN;
USE WAREHOUSE ORDERS_TRANSFORM_WH;
CALL ORDERS_PROD.OPS.RUN_ORDERS('b03', TRUE);  -- synthetic feed after §3
CALL ORDERS_PROD.OPS.RUN_ORDERS('b03', FALSE); -- NO_NEW_RELEASES with unchanged input
CALL ORDERS_PROD.OPS.RUN_ORDERS('partial', FALSE); -- expected error; no publish
```

Use the BI role to verify Tuesday `170.00 | 2` and no Monday row. Repeat §3.2 against the rehearsal source and call the runner again: the `CALL` must fail, the serving result and successful-publication count remain unchanged, and the false release has no receipt. Reset the synthetic row and retry. Also drill an `INSERT` failure in the publication transaction (for example, temporarily revoke the runner's evidence-table `INSERT` in a rehearsal): verify the previous BI result survives and no receipt is written. Do not catch errors and return a success-shaped value.

**Concurrency invariant:** only one process can write `INPUT_SNAPSHOT`, `BUILD`, or `SERVING` at a time. `NO_OVERLAP` governs one task graph, not interactive sessions, another task or Airflow. `WRITEBACK = FALSE` is not a data lock. Restrict execution roles and make operators stop and drain the active writer before manual `CALL`, full-refresh, deploy, or cutover. Standard Snowflake primary/unique constraints do not enforce this invariant. If independent writers cannot be ruled out operationally, use separate candidates/inputs per run and a serialized, concurrency-tested publisher rather than reusing this procedure unchanged.

## 6. Production recipe 1: Snowflake Tasks and full CI

```text
Reviewed checkout -> full build on CI fixture -> deploy
Snowpipe release -> scheduled user-managed task -> RUN_ORDERS -> committed BI serving table
                                                -> task history and alerting
```

**Good fit:** small DAG, local dependencies, predictable delivery cadence, and inexpensive full validation. **Bad fit:** a chain that waits on several external systems or a full CI build that blocks many contributors. Start here unless measured evidence requires more orchestration or more selective CI.

### 6.1 Full build for an isolated change

Use an `orders_ci` connection with `ORDERS_CI_RUN`, `ORDERS_CI_WH`, and approved auth. Use a fresh schema name for each run. Run this in a Bash script: it creates a test schema, stops on any error, and removes only that schema after success. If validation fails, keep it briefly for evidence or run the explicit cleanup after diagnosis; §7 automates cleanup.

```bash
set -euo pipefail
snow sql -c orders_ci -q 'CREATE SCHEMA ORDERS_CI.CI_REVIEW_1'
snow dbt deploy ORDERS_CI.CI_REVIEW_1.ORDERS_DBT -c orders_ci \
  --source ./orders --dbt-version 1.12.3 --default-target ci \
  --default-env runtime --no-auto-compile --no-default-writeback
snow dbt execute -c orders_ci --env-vars '{"DBT_CI_SCHEMA":"CI_REVIEW_1"}' \
  ORDERS_CI.CI_REVIEW_1.ORDERS_DBT build --target ci
snow sql -c orders_ci -q 'DROP SCHEMA ORDERS_CI.CI_REVIEW_1'
```

Full build in an empty schema exercises first-time creation but not the incremental branch. To validate a key/model change, build with v1 only, then use an authorized fixture owner to append v2 and verify both date totals after a second build in the **same test schema**. Use disposable synthetic fixture copies for that drill instead of mutating the shared CI fixture under other runs.

### 6.2 Native task graph

Select one schedule appropriate for the delivery SLO. The build task owns the freeze/build/publish sequence. The finalizer records graph completion in task history even when build fails; it deliberately does not publish or convert the root failure into success. In production, route task alerts/notifications to an owner using §9 and optionally set an `ERROR_INTEGRATION` supported by your Snowflake cloud. The graph and project are in one schema for navigation.

```sql
USE ROLE ORDERS_RUN;
USE WAREHOUSE ORDERS_TRANSFORM_WH;

CREATE TASK ORDERS_PROD.PROJECTS.ORDERS_REFRESH
  WAREHOUSE = ORDERS_TRANSFORM_WH
  SCHEDULE = 'USING CRON */15 * * * * UTC'
  OVERLAP_POLICY = NO_OVERLAP
  USER_TASK_TIMEOUT_MS = 600000
  SUSPEND_TASK_AFTER_NUM_FAILURES = 3
AS
  CALL ORDERS_PROD.OPS.RUN_ORDERS(NULL, FALSE);

CREATE TASK ORDERS_PROD.PROJECTS.ORDERS_FINISH
  WAREHOUSE = ORDERS_TRANSFORM_WH
  FINALIZE = ORDERS_PROD.PROJECTS.ORDERS_REFRESH
AS
  SELECT SYSTEM$TASK_RUNTIME_INFO('CURRENT_TASK_GRAPH_RUN_GROUP_ID');

ALTER TASK ORDERS_PROD.PROJECTS.ORDERS_FINISH RESUME;
EXECUTE TASK ORDERS_PROD.PROJECTS.ORDERS_REFRESH;  -- check history and serving output
-- After the manual run completes successfully:
ALTER TASK ORDERS_PROD.PROJECTS.ORDERS_REFRESH RESUME;
```

The explicit warehouse is required for the dbt execution path; use the profile's warehouse here too. The graph runs as the task owner, not the human who issued `RESUME`. No overlap means a run can miss a scheduled slot; measure this as lag, not as success. The timeout must fit source/build/transaction durations. A 15-minute polling interval may wake a warehouse on idle runs and does not prove a producer met the delivery deadline. Consider a stream triggered by a durable upstream release ledger only after proving offset consumption and no lost work; never trigger on raw load activity as evidence of release. For manual backfill/retry, suspend the root, wait for the active graph (or explicitly cancel and verify it stopped), then call the same runner. Don't turn on retries for a deterministic data failure. If retries are allowed for transient failures, keep attempts bounded, and verify run completion and publication receipts before retrying an ambiguous cancellation.

For graph stage boundaries use `AFTER` if a downstream job must run **only** after a predecessor succeeds; `FINALIZE` is for reporting/cleanup, not success-dependent publication. Root/child configuration can pass parameters from `CONFIG` via `SYSTEM$GET_TASK_GRAPH_CONFIG`, but this schedule intentionally drains all available releases and needs no interpolated batch ID.

**Failure drill:** inject the valid-but-conflicting synthetic version, start a graph, and verify a failed root plus unchanged BI output and no new receipt. Do not interpret a successful finalizer as graph success. Measure idle versus busy task cost and verify that suspension triggers an independent freshness alert.

## 7. Production recipe 2: GitHub Actions, OIDC, and Slim CI

```text
Reviewed internal PR -> OIDC (CI identity) -> disposable PR schema -> full or selective build
                                  optional -> read approved prod refs and prior state
Protected main SHA -> approval and drain -> OIDC (deploy identity) -> smoke -> update live
                                         -> runtime owner verifies/publishes -> resume
```

**Good fit:** a large DAG with frequent small changes and a measurable full-CI bottleneck. **Bad fit:** a small DAG, untrusted PRs, or environments where CI must not read production data. This recipe replaces the validation/deploy entry point; it does not add another production scheduler.

### 7.1 Separate identities and choose an isolation policy

In GitHub, create environments `orders-ci` and `orders-prod`. Restrict prod to protected `main`, require approval, and prevent self-approval where available. Require approval of **trusted** internal changes before granting dbt code a Snowflake identity. The example skips forks; use a separate credential-free check for them and don't substitute `pull_request_target` with checkout of PR code. Under each environment set `SNOWFLAKE_ACCOUNT`, `SNOWFLAKE_USER` (matching the users below) and `ORDERS_CLI_VERSION` (an exact validated CLI version; start from `3.36.0` for these examples). Set `ORDERS_CI_MODE=full` initially in `orders-ci`; only opt into `slim` after access and validation drills. Review and pin the two actions to verified commit SHAs in your repository; the copyable example uses their release lines.

Create separate service users. Replace the sample `SUBJECT` literals with the actual GitHub subject for each environment (see the [OIDC subject reference](https://docs.github.com/en/actions/reference/security/oidc) and [Snowflake WIF setup](https://docs.snowflake.com/en/developer-guide/cicd/github-action)). New GitHub repos can have owner/repo numeric IDs in the subject; the names-only example below is not universal. Apply the account's approved network policy; don't disable it to get a runner connected.

```sql
USE ROLE SECURITYADMIN;
CREATE USER ORDERS_GHA_CI TYPE = SERVICE
  WORKLOAD_IDENTITY = (TYPE = OIDC ISSUER = 'https://token.actions.githubusercontent.com'
    SUBJECT = 'repo:example-org/example-repo:environment:orders-ci')
  DEFAULT_ROLE = ORDERS_CI_RUN DEFAULT_WAREHOUSE = ORDERS_CI_WH;
CREATE USER ORDERS_GHA_DEPLOY TYPE = SERVICE
  WORKLOAD_IDENTITY = (TYPE = OIDC ISSUER = 'https://token.actions.githubusercontent.com'
    SUBJECT = 'repo:example-org/example-repo:environment:orders-prod')
  DEFAULT_ROLE = ORDERS_DEPLOY DEFAULT_WAREHOUSE = ORDERS_CI_WH;
GRANT ROLE ORDERS_CI_RUN TO USER ORDERS_GHA_CI;
GRANT ROLE ORDERS_DEPLOY TO USER ORDERS_GHA_DEPLOY;
```

| Input isolation | Benefit | Cost and boundary |
| --- | --- | --- |
| Synthetic fixture + full build | No prod data; clean creation of all nodes | Doesn't represent production skew or every source shape |
| Sanitized data in an isolated CI database/schema or approved zero-copy clone | Higher fidelity and can exercise an incremental existing target | Clone is not sanitization; check policies, grants, divergence/retention, and cleanup |
| Native defer to approved production relations | Avoids building unchanged `ref()` relations | Real access to data/artifacts; cross-environment tests may read both sides, and prod tables can change underneath CI |

`state:modified+` selects modified nodes plus descendants. `--defer` resolves an unbuilt upstream `ref()` to the baseline relation when applicable. It doesn't redirect `source()` or grant permission. The `ci_slim` source config explicitly points to the same approved read contract as prod. If those relations contain sensitive data or can't be used consistently, keep the full fixture build or use an isolated sanitized baseline and its own manifest. Keep security grants off until approval; a variable or a per-PR schema is not an RBAC boundary.

After the first successful reference build creates all relations, a governance-approved owner can add:

```sql
USE ROLE SECURITYADMIN;
GRANT USAGE ON DATABASE ORDERS_PROD TO ROLE ORDERS_CI_RUN;
GRANT USAGE ON SCHEMA ORDERS_PROD.PROJECTS TO ROLE ORDERS_CI_RUN;
GRANT USAGE ON SCHEMA ORDERS_PROD.OPS TO ROLE ORDERS_CI_RUN;
GRANT USAGE ON SCHEMA ORDERS_PROD.BUILD TO ROLE ORDERS_CI_RUN;
GRANT MONITOR ON DBT PROJECT ORDERS_PROD.PROJECTS.ORDERS_DBT TO ROLE ORDERS_CI_RUN;
GRANT SELECT ON VIEW ORDERS_PROD.OPS.V_ORDERS_INPUT TO ROLE ORDERS_CI_RUN;
GRANT SELECT ON VIEW ORDERS_PROD.BUILD.STG_ORDERS TO ROLE ORDERS_CI_RUN;
GRANT SELECT ON TABLE ORDERS_PROD.BUILD.FCT_ORDERS TO ROLE ORDERS_CI_RUN;
GRANT SELECT ON TABLE ORDERS_PROD.BUILD.MART_DAILY_REVENUE TO ROLE ORDERS_CI_RUN;
```

Use explicit relation grants; verify they survive model replacements (`copy_grants` in the sample) and don't broaden when adding a model. CI must still be denied `INSERT`, `CREATE`, and execution on the production project. On sensitive feeds treat *both* artifacts and deferred relations as governed data. Results from mutable/deferred upstream relations are fast feedback, not reproducible proof of a release. The deployment smoke run below is a fresh, isolated full build.

### 7.2 Complete PR workflow and explicit fallback

Save as `.github/workflows/orders-ci.yml` in a practice repo whose dbt directory is `orders/`. A distinct schema per PR, run, and attempt avoids stale local relations biasing defer. A cancel after statement submission can outlive the runner; clean abandoned schemas with a separate bounded janitor that checks active runs and age. Don't assume the `always()` step covers a lost runner.

```yaml
name: Orders CI
on:
  pull_request:
    branches: [main]

defaults:
  run:
    shell: bash

jobs:
  validate:
    if: github.event.pull_request.head.repo.full_name == github.repository
    environment: orders-ci
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: read
      id-token: write
    env:
      SNOWFLAKE_ACCOUNT: ${{ vars.SNOWFLAKE_ACCOUNT }}
      SNOWFLAKE_USER: ${{ vars.SNOWFLAKE_USER }}
      SNOWFLAKE_ROLE: ORDERS_CI_RUN
      SNOWFLAKE_WAREHOUSE: ORDERS_CI_WH
      PR_NUMBER: ${{ github.event.pull_request.number }}
      CI_MODE: ${{ vars.ORDERS_CI_MODE || 'full' }}
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: snowflakedb/snowflake-actions@v3
        with:
          use-oidc: true
          cli-version: ${{ vars.ORDERS_CLI_VERSION }}
      - name: Create unique CI schema
        id: schema
        run: |
          schema="CI_PR_${PR_NUMBER}_${GITHUB_RUN_ID}_${GITHUB_RUN_ATTEMPT}"
          [[ "$schema" =~ ^CI_PR_[0-9]+_[0-9]+_[0-9]+$ ]]
          snow sql -x -q "CREATE SCHEMA ORDERS_CI.${schema}"
          printf 'name=%s\n' "$schema" >> "$GITHUB_OUTPUT"
      - name: Deploy and validate
        env:
          CI_SCHEMA: ${{ steps.schema.outputs.name }}
        run: |
          token=$(snow auth oidc read-token --type github)
          echo "::add-mask::$token"
          export SNOWFLAKE_TOKEN="$token"
          project="ORDERS_CI.${CI_SCHEMA}.ORDERS_DBT"
          snow dbt deploy "$project" -x --source ./orders --git-commit "$GITHUB_SHA" \
            --dbt-version 1.12.3 --default-target ci --default-env runtime \
            --no-auto-compile --no-default-writeback

          target=ci
          imports=()
          args=()
          case "$CI_MODE" in
            slim)
              # Filter to full prod build artifacts for this pinned engine, not auto-compile.
              state="SYSTEM\$DBT_GET_LAST_SUCCESSFUL_RUN_TARGET('ORDERS_PROD.PROJECTS.ORDERS_DBT','build','target_core_1_12_3')"
              check=$(snow sql -x --format JSON -q "SELECT IFF(${state} IS NULL, 'full', 'slim') AS CI_MODE")
              mode=$(jq -er 'if length == 1 then .[0].CI_MODE else error("Expected one preflight row") end' <<< "$check")
              case "$mode" in
                slim)
                  target=ci_slim
                  imports=(--import "${state} AS 'state'")
                  args=(--state ./imports/state --defer --select 'state:modified+')
                  ;;
                full) echo "No qualifying baseline in the retention window; running full fixture CI." ;;
                *) echo "Unexpected Snowflake preflight result: $mode" >&2; exit 1 ;;
              esac
              ;;
            full) echo "Full fixture CI selected." ;;
            *) echo "Unsupported CI mode: $CI_MODE" >&2; exit 1 ;;
          esac
          overrides=$(jq -cn --arg schema "$CI_SCHEMA" '{DBT_CI_SCHEMA: $schema}')
          snow dbt execute -x --env-vars "$overrides" "${imports[@]}" \
            "$project" build --target "$target" "${args[@]}"
      - name: Drop this run's schema
        if: always() && steps.schema.outputs.name != ''
        env:
          CI_SCHEMA: ${{ steps.schema.outputs.name }}
        run: |
          [[ "$CI_SCHEMA" =~ ^CI_PR_[0-9]+_[0-9]+_[0-9]+$ ]]
          token=$(snow auth oidc read-token --type github)
          echo "::add-mask::$token"
          export SNOWFLAKE_TOKEN="$token"
          snow sql -x -q "DROP SCHEMA ORDERS_CI.${CI_SCHEMA}"
```

GitHub's explicit `shell: bash` enables fail-fast mode and pipeline failure propagation. The [OIDC read-token command](https://docs.snowflake.com/en/developer-guide/snowflake-cli/command-reference/auth-commands/read-token) refreshes the credential for validation and for cleanup, which can run long after the setup token expired. Mask it before export and never enable shell tracing. If deployment/preflight itself can exceed the token lifetime, refresh again before starting the next CLI process.

`--import … AS 'state'` from `LAST_*_RUN_TARGET` mounts standalone artifacts at `./imports/state`. A specific execution via `SYSTEM$LOCATE_DBT_ARTIFACTS('<query_id>') AS 'state'` instead puts standalone artifacts in `./imports/state/target`. The runner's custom `--target-path` filters **which executions qualify**; it doesn't rename that standalone results directory. Prefer a pinned, **published** query ID when exact reproducibility matters: the latest successful dbt execution can change between the preflight and import, and build success alone isn't publication. No qualifying build in the previous 14 days leads to full CI; permission failures, malformed artifacts, and failing tests are errors, not fallback triggers. For an engine migration explicitly select full CI, use a new versioned `--target-path` in the prod runner, and enable Slim only after validating the new state. Full CI is also the right choice for materialization/grant changes, graph-wide macros and pre-release validation.

| Do not confuse | Unit of work |
| --- | --- |
| Slim CI | Changed nodes/descendants from `manifest.json` |
| Incremental materialization | Changed rows or partitions of one selected node |
| [dbt State](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-dbt-state-integration) | Optional dbt Labs service deciding what can be reused; separate agreement, credentials, egress and compatibility |

**Drills:** one modified leaf; an upstream change with downstream changes; no qualifying baseline; a revoked `MONITOR` grant; a denied read on a deferred ref; a failing test. The first two must select the expected nodes, the third must run full CI, and the remaining three must fail. If no nodes match, verify whether the PR actually changed dbt resources; a zero-node build is not evidence that changed SQL ran. Confirm `ORDERS_PROD` received no CI writes and the PR schema was cleaned up. The pipeline prints execution output, then drops the tester; to retain diagnostics before cleanup, add a restricted evidence step or reproduce using recipe 1, which leaves a failed schema for inspection.

### 7.3 Guarded deploy of the exact reviewed revision

Save as `.github/workflows/orders-deploy.yml`. Configure branch protection so required checks and review precede merges. Use a protected-environment reviewer as the **deploy handoff**: before approval, suspend/pause the current production scheduler and verify no root, CALL, dbt child queries, or queued retry can write. No automatic resume on deploy failure. This manual gate is deliberate; if automating it, use a deployment control plane that actually drains and excludes every writer. The job holds a GitHub deployment concurrency slot, not a Snowflake or Airflow lock.

```yaml
name: Orders deploy
on:
  push:
    branches: [main]

concurrency:
  group: orders-production-deploy
  cancel-in-progress: false

jobs:
  promote:
    environment: orders-prod
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: read
      id-token: write
    env:
      SNOWFLAKE_ACCOUNT: ${{ vars.SNOWFLAKE_ACCOUNT }}
      SNOWFLAKE_USER: ${{ vars.SNOWFLAKE_USER }}
      SNOWFLAKE_ROLE: ORDERS_DEPLOY
      SNOWFLAKE_WAREHOUSE: ORDERS_CI_WH
      GH_TOKEN: ${{ github.token }}
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.sha }}
          persist-credentials: false
      - uses: snowflakedb/snowflake-actions@v3
        with:
          use-oidc: true
          cli-version: ${{ vars.ORDERS_CLI_VERSION }}
      - name: Full smoke on the exact merged commit
        shell: bash
        run: |
          [[ "$(git rev-parse HEAD)" == "$GITHUB_SHA" ]]
          smoke=ORDERS_CI.SMOKE.ORDERS_DBT

          # Remove only prior smoke outputs so the build tests clean creation.
          snow sql -x -q 'DROP VIEW IF EXISTS ORDERS_CI.SMOKE.STG_ORDERS;
                          DROP TABLE IF EXISTS ORDERS_CI.SMOKE.FCT_ORDERS;
                          DROP TABLE IF EXISTS ORDERS_CI.SMOKE.MART_DAILY_REVENUE;'
          snow dbt deploy "$smoke" -x --source ./orders --git-commit "$GITHUB_SHA" \
            --dbt-version 1.12.3 --default-target smoke --default-env runtime \
            --no-auto-compile --no-default-writeback
          snow dbt execute -x "$smoke" build --target smoke
      - name: Deploy to production after a successful smoke
        shell: bash
        run: |
          [[ "$(gh api "repos/${GITHUB_REPOSITORY}/commits/main" --jq .sha)" == "$GITHUB_SHA" ]]
          token=$(snow auth oidc read-token --type github)
          echo "::add-mask::$token"
          export SNOWFLAKE_TOKEN="$token"
          snow dbt deploy ORDERS_PROD.PROJECTS.ORDERS_DBT -x \
            --source ./orders --git-commit "$GITHUB_SHA" --dbt-version 1.12.3 \
            --default-target prod --default-env runtime --no-auto-compile --no-default-writeback
          snow sql -x -q 'DESCRIBE DBT PROJECT ORDERS_PROD.PROJECTS.ORDERS_DBT'
```

Run the post-deploy smoke **as the runtime owner**, not the deployer: call `ORDERS_PROD.OPS.RUN_ORDERS(NULL, TRUE)` in the maintenance window, correlate its query ID and deployed SHA to the publication receipt, and verify the serving output before resuming the chosen scheduler. This call publishes only if the pinned code, the current data, tests, and copy succeed. In migration or schema changes, rehearse on a shadow environment first; successful data tests are limited to what you assert. Verify the SHA before resuming if several commits were approved during the window. Roll back by redeploying a known revision with its matching version, profile and packages, not by using `--force`.

## 8. Production recipe 3: Airflow orchestrates, Snowflake runs dbt

```text
External producer/parent DAG supplies batch ID
       -> sensor waits for released nonempty batch (not "file exists")
       -> SQL CALL to Snowflake performs native dbt build and publish
       -> check durable receipt -> downstream dependencies
```

**Good fit:** Airflow already owns cross-system dependencies, one operator needs to trace a producer run to publication, or backfills must be coordinated with other systems. **Bad fit:** deploying a new orchestration service for a single Snowflake schedule. The use of Airflow does not make this a local dbt Core run; the Snowflake provider sends SQL and Snowflake runs the managed engine.

### 8.1 Install/authorize the scheduler and DAG

Use an existing Airflow 3.x deployment and lock `apache-airflow-providers-snowflake` and its dependencies with that deployment's supported version/constraints. Add a dedicated Snowflake `TYPE = SERVICE` user with your approved workload identity or public key, and grant it `ORDERS_RUN`, not the deploy role. In Airflow's secret backend create connection `orders_snowflake` of type `snowflake`: account identifier, service login, database `ORDERS_PROD`, schema `OPS`, warehouse `ORDERS_TRANSFORM_WH`, and role `ORDERS_RUN`. For key-pair auth store the private key in the secret backend or a mounted secret file (provider extras `private_key_content` or `private_key_file`); don't commit it. See the [provider connection options](https://airflow.apache.org/docs/apache-airflow-providers-snowflake/stable/connections/snowflake.html) for WIF and auth settings. Configure connection session parameters `ABORT_DETACHED_QUERY = TRUE` and `STATEMENT_TIMEOUT_IN_SECONDS = 600` for this example and test disconnect behavior; verify from Snowflake history before retrying an ambiguous run.

Create a one-slot Airflow pool `orders_prod_writer`. Before enabling the DAG, suspend and drain the Snowflake root if recipe 1 was running. This DAG is externally triggered: the parent workflow must pass an actual immutable batch ID. It does not infer a delivery identifier from wall time. Alert separately if the expected producer never triggers it. Add this to the deployment's DAGs:

```python
from datetime import timedelta

import pendulum
from airflow.providers.common.sql.operators.sql import SQLExecuteQueryOperator
from airflow.providers.common.sql.sensors.sql import SqlSensor
from airflow.sdk import DAG, Param

CONN = "orders_snowflake"
PARAMETERS = {"batch_id": "{{ params.batch_id }}"}

with DAG(
    dag_id="orders_native_dbt",
    start_date=pendulum.datetime(2026, 12, 21, tz="UTC"),
    schedule=None,
    catchup=False,
    max_active_runs=1,
    params={"batch_id": Param(type="string", pattern=r"^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$")},
    default_args={"retries": 0},
) as dag:
    ready = SqlSensor(
        task_id="wait_for_release",
        conn_id=CONN,
        sql=(
            "SELECT IFF(EXISTS (SELECT 1 FROM ORDERS_PROD.OPS.V_ORDERS_FEED "
            "WHERE BATCH_ID = %(batch_id)s), 1, 0)"
        ),
        parameters=PARAMETERS,
        mode="reschedule",
        deferrable=False,
        poke_interval=60,
        timeout=1800,
    )
    build_and_publish = SQLExecuteQueryOperator(
        task_id="build_and_publish",
        conn_id=CONN,
        pool="orders_prod_writer",
        sql="CALL ORDERS_PROD.OPS.RUN_ORDERS(%(batch_id)s, FALSE)",
        parameters=PARAMETERS,
        autocommit=True,
        execution_timeout=timedelta(minutes=13),
        do_xcom_push=False,
    )
    receipt = SqlSensor(
        task_id="verify_publication",
        conn_id=CONN,
        sql=(
            "SELECT IFF(EXISTS (SELECT 1 FROM ORDERS_PROD.OPS.PUBLICATION_BATCH "
            "WHERE BATCH_ID = %(batch_id)s), 1, 0)"
        ),
        parameters=PARAMETERS,
        mode="reschedule",
        deferrable=False,
        poke_interval=30,
        timeout=120,
    )
    ready >> build_and_publish >> receipt
```

Use the Snowflake connector's default `pyformat` binding as shown; the batch ID is a parameter, not interpolated into the SQL text. Airflow templating renders the parameter value. The in-procedure check closes the race between the sensor and the input freeze. The receipt is the common contract for any downstream task. If the batch was already published, it is valid for this flow to reuse the existing receipt. The pool protects Airflow tasks that honor it, not another scheduler, SQL worksheets, or a detached query.

```bash
airflow pools set orders_prod_writer 1 'Single writer for shared Orders candidates'
airflow dags unpause orders_native_dbt
airflow dags trigger orders_native_dbt --conf '{"batch_id":"b03"}'
```

Rehearse with `b03` and then with unreleased `partial`: the latter must stop at the sensor and have no receipt. Have the external producer use the same invocation pattern only after assigning the durable batch ID. For historical replay submit a **released** ID through the same gate. This runner rebuilds current truth, not a historical as-of view, and skips already-published input when nothing changed. An as-of replay needs a separate target, historical input snapshots and a distinct publication policy. For a transient failure, compare the receipt and live query state before clearing the Airflow task. Do not blindly retry or start a second SQL writer after a worker timeout.

### 8.2 Move from an external dbt Core runner

1. Inventory package versions, commands/flags, macros, credentials, environment resolution, artifacts/state, required sources, DDL and published contracts. The [P09 external Core example](../../end-to-end-projects/P09_crypto_market_dbt/06_solution/README.md) is a useful contrast: changing who launches dbt does not require migrating all orchestration at once.
2. Deploy the same reviewed revision into a native shadow object; create isolated shadow targets and use the same immutable input as the external run. Keep both away from serving. Compare order-level `EXCEPT` in **both** directions and daily totals/counts, then run the late correction and replay drills.
3. Keep the external job as the only publisher until native access, model tests, state, SLO and cost thresholds pass. Pause it, stop/drain its outstanding queries and queues, reconcile the last batch, deploy the native revision, and choose one scheduler. Bootstrap a full build and verify receipts before changing downstream dependencies.
4. To fail back, suspend/drain native, restore the external runtime at its pinned revision and replay from a verified checkpoint. Reconcile or repair serving data separately if a change was published. Never run both schedulers against the shared build schema to "compare" outputs.

## 9. Monitoring, SLOs, alerting, and recovery

### 9.1 Diagnose in the right order

1. Look up the expected batch in the independent source schedule; use the [Snowpipe SLO and error workflow](ingestion/07_snowpipe_file_auto_ingest.md#74-alerting-and-slos) for missing, failed, or partial deliveries.
2. Check the `CALL` (or Task/Airflow run), then `EXECUTE DBT PROJECT`, then the individual model/test query. A failed gate may not have called dbt; a successful dbt run may still have failed at publication. Use task query ID to inspect the outer task statement, not as the dbt ID.
3. Check `PUBLICATION_BATCH` for the first successful receipt and `PUBLICATION_RUN` for actual BI releases, including forced runs. Use dbt `LAST_DEPLOYED_FROM` for the commit at execution time; today's `DESCRIBE` output may refer to a different revision.

As the task owner, grant scoped task monitoring for recipe 1. Grant the appropriate warehouse monitor or use model owners for child query history; project `MONITOR` does not expose unrelated account queries.

```sql
GRANT MONITOR ON TASK ORDERS_PROD.PROJECTS.ORDERS_REFRESH TO ROLE ORDERS_MONITOR;

SELECT SCHEDULED_TIME, QUERY_START_TIME, COMPLETED_TIME, STATE, QUERY_ID, ERROR_MESSAGE
FROM TABLE(ORDERS_PROD.INFORMATION_SCHEMA.TASK_HISTORY(
  DATABASE_NAME => 'ORDERS_PROD', SCHEMA_NAME => 'PROJECTS', TASK_NAME => 'ORDERS_REFRESH',
  SCHEDULED_TIME_RANGE_START => DATEADD('hour', -6, CURRENT_TIMESTAMP()), RESULT_LIMIT => 50
))
ORDER BY SCHEDULED_TIME DESC;

SELECT H.QUERY_ID, H.QUERY_START_TIME, H.QUERY_END_TIME, H.STATE, H.ERROR_MESSAGE,
       H.LAST_DEPLOYED_FROM:git_commit::VARCHAR AS GIT_COMMIT,
       P.PUBLISHED_AT, P.INPUT_ROWS
FROM TABLE(ORDERS_PROD.INFORMATION_SCHEMA.DBT_PROJECT_EXECUTION_HISTORY(
  DATABASE => 'ORDERS_PROD', SCHEMA => 'PROJECTS', OBJECT_NAME => 'ORDERS_DBT',
  START_TIME_RANGE_START => DATEADD('hour', -6, CURRENT_TIMESTAMP()), RESULT_LIMIT => 50
)) H
LEFT JOIN ORDERS_PROD.OPS.PUBLICATION_RUN P ON P.DBT_QUERY_ID = H.QUERY_ID
ORDER BY H.QUERY_START_TIME DESC;

SELECT QUERY_ID, EXECUTION_STATUS, TOTAL_ELAPSED_TIME, QUEUED_OVERLOAD_TIME,
       BYTES_SCANNED, ERROR_MESSAGE
FROM TABLE(ORDERS_PROD.INFORMATION_SCHEMA.QUERY_HISTORY_BY_WAREHOUSE(
  WAREHOUSE_NAME => 'ORDERS_TRANSFORM_WH',
  END_TIME_RANGE_START => DATEADD('hour', -1, CURRENT_TIMESTAMP()), RESULT_LIMIT => 500
))
ORDER BY START_TIME DESC;
```

In the first two queries a row limit applies to the function, before an outer filter. Tune time ranges/visibility accordingly. Information Schema dbt history has a seven-day window; `SNOWFLAKE.ACCOUNT_USAGE.DBT_PROJECT_EXECUTION_HISTORY` is longer-lived (365 days) but can lag by up to two hours. Use it for retrospective analysis, not a five-minute page. Long-term evidence should capture deployment SHA/runtime version, query IDs, batch IDs, time and failure class; apply access control and retention to logs and data samples.

For a known dbt execution ID:

```sql
SET DBT_RUN_ID = '<dbt_execution_query_id>';
SELECT SYSTEM$GET_DBT_LOG($DBT_RUN_ID);
SELECT SYSTEM$LOCATE_DBT_ARTIFACTS($DBT_RUN_ID);
SELECT SYSTEM$LOCATE_DBT_ARCHIVE($DBT_RUN_ID);
```

In Snowsight, open the run's **Query Details → dbt Output** and **DAG**. Check skip/fail status and the affected model query IDs; column-level lineage needs materialized objects and can have gaps. Use `manifest.json` to inspect definitions/lineage, `run_results.json` to inspect actual node execution, and `sources.json` for source freshness. Not every command writes every artifact. Run `source freshness` with the intended input/target separately; `build` doesn't imply freshness. Locate and copy approved evidence before per-query artifacts expire (up to 14 days); inspect the generated folder with `LIST` and download from the URL using `GET` in a supported client. A fast config or privilege failure may never upload a result; use query history and stdout/error details, not a state-based retry with nonexistent artifacts.

For deeper diagnosis, set telemetry on the dedicated schema (schema owner). Grant access to the relevant event data only; don't expose the whole account's logs to CI. Inspect the active `EVENT_TABLE` before choosing the table name. Keep tracing/metrics at a measured level rather than enabling verbose telemetry account-wide indefinitely.

```sql
ALTER SCHEMA ORDERS_PROD.PROJECTS SET LOG_LEVEL = 'INFO';
-- Enable for a bounded diagnostic window if needed:
-- ALTER SCHEMA ORDERS_PROD.PROJECTS SET TRACE_LEVEL = 'ALWAYS', METRIC_LEVEL = 'ALL';

SELECT TIMESTAMP, RECORD:"severity_text"::VARCHAR AS SEVERITY, VALUE::VARCHAR AS MESSAGE
FROM SNOWFLAKE.TELEMETRY.EVENTS
WHERE RESOURCE_ATTRIBUTES:"snow.executable.type"::VARCHAR = 'DBT_PROJECT'
  AND RESOURCE_ATTRIBUTES:"snow.query.id"::VARCHAR = $DBT_RUN_ID
  AND SCOPE:"name"::VARCHAR = 'snow.dbt.logger'
  AND TIMESTAMP >= DATEADD('day', -1, CURRENT_TIMESTAMP())
ORDER BY TIMESTAMP
LIMIT 200;
```

### 9.2 Make deadlines observable even on quiet days

| SLI / example target | Correct denominator or clock | Alert and action |
| --- | --- | --- |
| 99% of expected deliveries published by their consumer deadline over 30 days | All due slots from the producer schedule, including slots never observed | Page for overdue missing release or publication; route to the owner of the failed stage |
| p95 release → first BI receipt within 25 minutes | Completed, reconciled, nonempty batches; show sample count and oldest pending release separately | Pending older than 25 minutes is a separate alert, not omitted as an incomplete measurement |
| No business-test failure reaches serving | Every promotion and build | Alert on failed build; compare serving checksum or reconciliation with last known publication |
| Runtime p95 < 10 minutes and no sustained queuing | Same size/load cases; separate busy and idle runs | Diagnose warehouse resume, query queue, model scan, and tests before raising thread count |
| Alert service running | Alert history and an independently evaluated heartbeat | An empty incident view is not proof of working monitoring |

These are example objectives, not product guarantees. A quiet source can be valid if its expected schedule says so; require independent schedule coverage and explicit empty acknowledgements if agreed. In the actual Snowpipe setup, this query preserves the original slot ID for audit and handles an approved replacement when it has its own receipt. Keep unrecovered deadlines in the historical denominator even after resolving the page.

```sql
WITH due AS (
  SELECT E.BATCH_ID AS EXPECTED_BATCH, E.OWNER_TEAM,
         DATEADD('minute', 25, E.RELEASE_DUE_AT) AS BI_DUE_AT,
         LEAST_IGNORE_NULLS(P.PUBLISHED_AT, R.PUBLISHED_AT) AS PUBLISHED_AT
  FROM INGEST_DB.OPERATIONS.SNOWPIPE_EXPECTED_DELIVERY E
  LEFT JOIN ORDERS_PROD.OPS.PUBLICATION_BATCH P ON P.BATCH_ID = E.BATCH_ID
  LEFT JOIN ORDERS_PROD.OPS.PUBLICATION_BATCH R ON R.BATCH_ID = E.SUPERSEDED_BY_BATCH_ID
  WHERE E.DATASET = 'ORDERS'
    AND DATEADD('minute', 25, E.RELEASE_DUE_AT)
          BETWEEN DATEADD('day', -30, CURRENT_TIMESTAMP()) AND CURRENT_TIMESTAMP()
)
SELECT *, COALESCE(PUBLISHED_AT <= BI_DUE_AT, FALSE) AS MET_SLO FROM due;
```

Use the ingestion owner's approved scoped view/grants for the expected schedule; don't give dbt job identities access to the whole upstream ledger. The example takes the first of the original and the approved replacement receipt, if present. If the SLO is original-delivery-only, use the original receipt alone. Agree on policy before treating replacement deliveries as SLO successes; a replacement published after the original deadline remains a miss.

The shared foundation also supports this SLI query without a cloud setup. The first query scans feed data for the lab; at volume monitor a governed per-batch release ledger joined to the receipts instead.

```sql
WITH released AS (
  SELECT BATCH_ID, MIN(RELEASED_AT) AS RELEASED_AT
  FROM ORDERS_PROD.OPS.V_ORDERS_FEED GROUP BY BATCH_ID
)
SELECT I.BATCH_ID, I.RELEASED_AT, DATEDIFF('second', I.RELEASED_AT, CURRENT_TIMESTAMP()) AS AGE_SECONDS
FROM released I
LEFT JOIN ORDERS_PROD.OPS.PUBLICATION_BATCH P ON P.BATCH_ID = I.BATCH_ID
WHERE P.BATCH_ID IS NULL AND I.RELEASED_AT < DATEADD('minute', -25, CURRENT_TIMESTAMP())
ORDER BY I.RELEASED_AT;

SELECT COUNT(*) AS SAMPLES,
       PERCENTILE_CONT(0.95) WITHIN GROUP (
         ORDER BY DATEDIFF('second', RELEASED_AT, PUBLISHED_AT)
       ) AS P95_RELEASE_TO_RECEIPT_SECONDS
FROM ORDERS_PROD.OPS.PUBLICATION_BATCH
WHERE PUBLISHED_AT >= DATEADD('day', -30, CURRENT_TIMESTAMP());
```

Optional scheduled alert using a **verified** Snowflake-user on-call email; replace `orders-oncall@example.com` with that verified address. Route build failures using task failure notifications or Airflow's failure notification system as appropriate; the alert below covers the independent, released-but-unpublished case in both modes. Keep notifications free of payloads and secrets. Confirm the account permits scheduled alerts.

```sql
-- Integration administrator:
CREATE NOTIFICATION INTEGRATION ORDERS_DBT_EMAIL
  TYPE = EMAIL ENABLED = TRUE ALLOWED_RECIPIENTS = ('orders-oncall@example.com');

USE ROLE SECURITYADMIN;
GRANT USAGE ON INTEGRATION ORDERS_DBT_EMAIL TO ROLE ORDERS_MONITOR;
GRANT CREATE ALERT ON SCHEMA ORDERS_PROD.OPS TO ROLE ORDERS_MONITOR;
GRANT EXECUTE ALERT ON ACCOUNT TO ROLE ORDERS_MONITOR;

USE ROLE ORDERS_MONITOR;
CREATE ALERT ORDERS_PROD.OPS.ORDERS_PUBLISH_DEADLINE
  WAREHOUSE = ORDERS_TRANSFORM_WH SCHEDULE = '5 MINUTE'
  IF (EXISTS (
    SELECT 1
    FROM ORDERS_PROD.OPS.V_ORDERS_FEED I
    WHERE I.RELEASED_AT < DATEADD('minute', -25, CURRENT_TIMESTAMP())
      AND NOT EXISTS (SELECT 1 FROM ORDERS_PROD.OPS.PUBLICATION_BATCH P WHERE P.BATCH_ID = I.BATCH_ID)
  ))
  THEN CALL SYSTEM$SEND_EMAIL('ORDERS_DBT_EMAIL', 'orders-oncall@example.com',
    'Orders: released batch overdue for BI',
    'Inspect ORDERS_PROD.OPS.V_ORDERS_FEED by BATCH_ID, publication receipts, and recent dbt/task history.');
EXECUTE ALERT ORDERS_PROD.OPS.ORDERS_PUBLISH_DEADLINE;
ALTER ALERT ORDERS_PROD.OPS.ORDERS_PUBLISH_DEADLINE RESUME;
```

Test with a disposable overdue released record and the writer paused; confirm alert history **and delivery**. The alert repeats while the condition holds. For production routing, deduplicate/update/resolve incidents by dataset and batch in the notification consumer, send batch/query IDs from the incident evidence, and monitor the monitor. The publisher does not page on an expected batch it has never seen; use the independent expected-delivery signal above.

### 9.3 Incident runbook and rollback

| Symptom | First action | Safe recovery / evidence |
| --- | --- | --- |
| No expected release | Check verifier, pipe history, reject detail and expected slot | Repair/replay upstream; never fake `RELEASED` to start dbt |
| Execution failed before model work | Check both roles, warehouse, profile/environment, runtime and packages | Fix access/config, redeploy if required, and rerun the gated build |
| Build failed after some writes | Keep serving unchanged; identify node/query and source batch | Fix root cause, replay whole gated build in a controlled window; rebuild candidate from retained inputs if model logic or data changed |
| dbt succeeded but there is no receipt | Check procedure/commit errors, in-flight status and last serving result | Verify writer stopped and correct the publish error; re-run. Never insert an audit receipt manually to clear the incident |
| Bad code deployed | Pause/drain scheduler, identify SHA and engine of the last good deployment | Redeploy that revision and matching packages/config; verify the project and run a controlled smoke |
| Bad data already visible | Treat as a data incident, notify consumers, pause writers | Restore a known good serving snapshot or rebuild from approved input under corrected code; reconcile publication evidence and replay pending releases |

Example diagnostic retry for a **specific** query with a `run_results.json`. Stop/drain the writer first. This reruns selected resources, not the production publish workflow, and is suitable for diagnosis only when the exact snapshot and code are controlled. Use the normal publish path after fixing and verifying the result.

```sql
EXECUTE DBT PROJECT ORDERS_PROD.PROJECTS.ORDERS_DBT
  ARGS = 'build --target prod --state ./imports/state/target --select result:error+'
  IMPORTS = (SYSTEM$LOCATE_DBT_ARTIFACTS('<failed_dbt_execution_query_id>') AS 'state')
  WRITEBACK = FALSE;
```

`result:error+` targets errored nodes and descendants, not every failing data test. For a test with `fail` status use `1+result:fail+` as appropriate; if no trustworthy state exists, use a full build. `--full-refresh` is different from `build`: it explicitly rebuilds incremental relations; test resource/time impacts in isolation. If candidate state is corrupt, repair or rebuild **only** the controlled target, then run a forced gated build, not a direct write to BI.

**Code rollback is not data rollback.** To restore serving quickly, stage and verify an eligible Time Travel version of the serving table or a pre-deploy clone before promoting it in a maintenance window. Use the known-good **serving table** version (timestamp or serving DML statement), not the `EXECUTE DBT PROJECT` ID as a proxy for its commit. If recovering to older source coverage, reconcile or reset the active consumption checkpoint alongside the restored data; the first-publication audit is historical evidence and should not be erased. This cookbook uses receipts as checkpoints under normal forward-only processing: for a serving rollback that invalidates those receipts, keep schedules stopped until corrected code has replayed and republished all currently accepted input, or extend the design with a separate active checkpoint and audited repair transaction. Test RTO and data reconciliation, not just redeploy time.

## 10. Cost model and performance decisions

Native dbt has no separate Snowflake per-user or dbt-project license fee. It consumes standard warehouse compute; both the outer session/task warehouse and the profile warehouse can be active. Align them unless isolation is worth the extra resumes. Also account for cloud-services adjustments, build/serving/snapshot storage and Time Travel, retention and clone divergence, telemetry, CI runners and Airflow infrastructure. dbt Labs services are priced separately. Costs for the upstream pipe are not eliminated by moving transformations.

For a simple single-cluster comparison:

```text
warehouse credits ≈ sum over warehouse/cluster active periods:
                    credit rate per hour × billed active seconds / 3600
billed seconds per start ≈ max(60, active seconds after start)
compute spend ≈ credits × contracted currency per credit
```

The first minute of compute after a warehouse start is billed at a 60-second minimum; after that, compute is billed per second. The active period includes billed idle time until suspension; do not sum model wall times as if parallel queries each independently started a warehouse. Model results below are examples, not measured prices. Assume one X-Small cluster estimated at `1 credit/hour`, isolated resumes, `60 s` trailing idle and no other overhead. Use your edition, rate and region.

| Comparison | Assumed billed time | Illustrative result |
| --- | --- | --- |
| 30 full vs 30 Slim CI runs/day | Full `240 + 60 s`; Slim `75 + 60 s` per run | `2.50` vs `1.125` credits/day; lower if runs share warm intervals, and verify any production-read policy cost |
| One job, aligned vs two active warehouses | `90 + 60 s` on one vs `90 + 60 s` on each | `0.0417` vs `0.0833` credits per run under these specific timings |
| Four isolated 20-second polls/hour vs one 60-second batch/hour | `4 × (20 + 60)` vs `60 + 60 s` | `0.0889` vs `0.0333` credits/hour; the batch may miss a 25-minute BI deadline |
| Daily full vs affected-date mart rebuild | Full `360 + 60 s`; selective `85 + 60 s` | `0.1167` vs `0.0403` credits/run before tracking/maintenance overhead; savings depend on affected partitions |

Run comparable experiments from the same commit, source snapshot and engine, with separate CI and production-like warehouses. Account for warm/cold cache and concurrent load. Record execution/query IDs, input counts, wall clock, resume/queue, scan bytes, credits and publication totals/freshness. Use `QUERY_ATTRIBUTION_HISTORY` for eligible per-query compute attribution (can lag up to eight hours; excludes warehouse idle) and `WAREHOUSE_METERING_HISTORY` for warehouse-level metering. Do not add these together as independent costs.

```sql
SELECT WAREHOUSE_NAME, SUM(CREDITS_USED_COMPUTE) AS COMPUTE_CREDITS,
       SUM(CREDITS_USED_CLOUD_SERVICES) AS RAW_CLOUD_SERVICES_CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE WAREHOUSE_NAME IN ('ORDERS_TRANSFORM_WH', 'ORDERS_CI_WH')
  AND START_TIME >= DATEADD('day', -7, CURRENT_TIMESTAMP())
GROUP BY WAREHOUSE_NAME;

SET ROOT_QUERY_ID = '<outer_call_or_dbt_query_id>';
SELECT WAREHOUSE_NAME, COUNT(*) AS ATTRIBUTED_QUERIES,
       SUM(CREDITS_ATTRIBUTED_COMPUTE) AS ATTRIBUTED_CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
WHERE START_TIME >= DATEADD('day', -7, CURRENT_TIMESTAMP())
  AND (QUERY_ID = $ROOT_QUERY_ID OR ROOT_QUERY_ID = $ROOT_QUERY_ID OR PARENT_QUERY_ID = $ROOT_QUERY_ID)
GROUP BY WAREHOUSE_NAME;
```

For nested runs, anchor cost to the outer query's root where attribution connects it; inspect model query IDs in Snowsight for executions not linked by the query tree, and deduplicate by `QUERY_ID`. Short queries may not be attributed. Cloud-services credits in the warehouse view are not necessarily net billed credits. Use account billing views for reconciliation. Don't enable more dbt threads or a larger warehouse just because a build is slow: sample the DAG's critical path, query queueing, spill and scans, then compare larger compute vs different SQL, lower concurrency, or a more selective schedule.

## 11. Acceptance checklist and teardown

- **Junior:** deploy from Workspace and CLI; explain code vs data; verify the published date totals.
- **Middle:** configure identities, prove denial outside each role, run v1/v2/replay with an existing fact, and drill an upstream partial delivery and failed test.
- **Senior:** prove failure leaves BI and receipts unchanged, compare full/Slim CI, verify rollback vs repair, and measure latency/cost with queue and idle included.
- **Architect:** defend runner/scheduler ownership, release and data contracts, retention and recovery, PR trust boundaries and SLOs. Record a decision to revisit when, for example, full CI exceeds the review budget or the snapshot dominates the warehouse time.

Design review prompts: What if two corrections arrive out of order? Why doesn't a successful deploy qualify as CI baseline state? Who may read the manifest or production refs? What prevents a duplicate task and Airflow from sharing a candidate? How do you know the original producer delivery was missing? What remains visible to BI after a failed test or a code rollback?

For the standalone lab, delete the `orders-dev` Workspace in Snowsight if no longer needed. With no running consumers or jobs, use the owners/administrators to drop **only the names you created for this rehearsal**. Skip the optional integration if it wasn't created. Keep audit evidence before deleting objects. Do not run these commands against a shared/live pipeline.

```sql
-- If recipe 3 was used, pause and drain its DAG first.
-- If recipe 1 or the alert was used, suspend and drain before dropping objects:
-- ALTER TASK ORDERS_PROD.PROJECTS.ORDERS_REFRESH SUSPEND;
-- ALTER ALERT ORDERS_PROD.OPS.ORDERS_PUBLISH_DEADLINE SUSPEND;
-- DROP NOTIFICATION INTEGRATION ORDERS_DBT_EMAIL;
-- DROP EXTERNAL ACCESS INTEGRATION ORDERS_LAB_DBT_PACKAGES;

USE ROLE SYSADMIN;
-- Drop rehearsal extensions before ORDERS_LAB; their fixture view can depend on it.
DROP DATABASE IF EXISTS ORDERS_PROD;
DROP DATABASE IF EXISTS ORDERS_CI;
DROP WAREHOUSE IF EXISTS ORDERS_TRANSFORM_WH;
DROP WAREHOUSE IF EXISTS ORDERS_CI_WH;
DROP DATABASE IF EXISTS ORDERS_LAB;
DROP WAREHOUSE IF EXISTS ORDERS_LAB_WH;
```

Have the identity administrator drop the dedicated service users and rehearsal roles when they are no longer used, and remove temporary connections, environment variables, approved alerts, and retained files as applicable. Never alter or drop the ingestion pipe/ledger as part of dbt teardown.

### References

- [dbt Projects on Snowflake overview](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake)
- [CREATE](https://docs.snowflake.com/en/sql-reference/sql/create-dbt-project), [ALTER / DEPLOY](https://docs.snowflake.com/en/sql-reference/sql/alter-dbt-project), [EXECUTE](https://docs.snowflake.com/en/sql-reference/sql/execute-dbt-project), [and access control](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-access-control)
- [Native CI/CD](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-ci-cd), [Slim CI and artifact imports](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-slim-ci-defer-to-prod)
- [Orchestration](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-orchestration), [monitoring](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-monitoring-observability), [costs](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-cost), [and migration from Core](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake-migrate-from-dbt-core)
