# Snowpipe Streaming: direct SDK ingestion, Kafka, and production recovery

Start here when the source produces **records** and the freshness objective cannot wait for cloud file micro-batches. The first lab sends two orders directly from an application to Snowflake. It requires no Kafka, stage, file-format object, or cloud event subscription. A local immutable input is used **only as a replayable application outbox**; Snowflake receives rows, not a file.

The examples use the **high-performance architecture**, not the classic Java ingest SDK. The direct lab pins Python SDK `1.10.0`; the Kafka example pins Snowflake Connector for Kafka `4.3.1`. Review release notes, supported platforms, and availability for your account before adopting either pin. No account is needed to read the guide or run local syntax checks. The account-level acceptance checks are listed in §11.

- [How Streaming works](#1-mental-model-what-happens-to-one-order)
- [Solution 1: direct application writer (no Kafka)](#2-direct-sdk-lab-first-load-restart-and-a-custom-pipe)
- [Solution 2: Kafka or Confluent + Connector v4](#3-production-solution-2-kafka-or-confluent--connector-v4--snowflake)
- [Solution 3: streaming + archive and replay](#4-production-solution-3-streaming-for-live--object-storage-for-recovery)
- [Errors and reconciliation](#5-error-handling-repair-and-completeness) · [Observability and SLOs](#6-production-observability-alerting-and-slos) · [Cost](#7-cost-estimate-the-full-pipeline-then-reconcile-the-bill) · [Capacity](#8-capacity-and-load-testing-documented-limits-vs-your-maximum)

## 1. Mental model: what happens to one order?

```mermaid
flowchart LR
    S[Replayable application source] --> W[Writer using the streaming SDK]
    W --> C[Channel on the target pipe]
    C --> P[Server-side streaming pipe]
    P -->|Valid rows| R[Raw Snowflake table]
    P -->|Supported row errors when enabled| E[Snowflake error table]
    R --> D[Validated downstream table]
    C -->|Committed progress and status| W
```

| Component | Responsibility | Not its responsibility |
|---|---|---|
| Producer / outbox | Keep events and stable positions available for recovery | Acknowledging a Snowflake commit |
| SDK client | Authenticate, buffer, transmit, and expose channel status. A Python client targets one database/schema/pipe; use another client for a different pipe | Deciding whether a rejected business event can be skipped |
| Channel | Streaming submission and commit state. A Named Channel belongs to a pipe | Ordering events across different channels |
| Streaming `PIPE` | Validate input, optionally transform or pre-cluster it, and deliver it to a target table | Waiting for all events for a date |
| Raw table | Hold queryable rows with sufficient identity and provenance for replay | Enforcing business uniqueness by declaring a standard-table `UNIQUE` constraint |
| Downstream | Apply quality rules, versioning, publication, and consumer-facing SLAs | Reconstructing missing source events without independent evidence |

### 1.1 Four clocks and two different confirmations

1. **Event time**: the business event happened at `10:15:00Z`. An offline device can publish that event hours later.
2. **Submitted**: the writer hands rows to the SDK; this can return before transmission. A **flush** gets buffered data to the server side, not proof it was inserted.
3. **Committed/visible**: the server processes a rowset and persists its progress; valid inserted rows become queryable. A committed offset may cover rows that were **rejected** under `ON_ERROR=CONTINUE`. Check inserts and errors separately. A query also has its own execution and observation delay.
4. **Released**: a downstream model or consumer can use the data. A committed row says nothing about whether a day is complete or whether downstream refresh ran.

For elapsed durations inside a writer use a monotonic clock. For timestamps exchanged between services use UTC and monitor clock skew. In this guide `INGESTED_AT` is the documented **writer handoff** timestamp, not a Snowflake commit timestamp. For append-only raw use `METADATA$ROW_LAST_COMMIT_TIME` with `ROW_TIMESTAMP=TRUE` for the latter. Do **not** put `CURRENT_TIMESTAMP()` in a streaming pipe or target default to stamp each row: the pipe can evaluate it at statement compilation and reuse the result.

### 1.2 Named vs Elastic Channels

| Option | Choose it when | Bad fit / trade-off |
|---|---|---|
| **Named Channel** | You need ordered submission for an individual source partition and exact restart from a durable position | You must define stable channel identity, exclusive ownership, source retention, and recovery. Too many tiny channels complicate metrics and sizing |
| **Elastic Channel** | Snowflake-managed channel lifecycle and scaling matter more than ordered recovery; telemetry with a business event ID and downstream deduplication is a common fit | There is no Named Channel offset-based exactly-once workflow; an ambiguous retry can duplicate data. Do not select it for non-idempotent CDC solely to simplify client code |

Snowflake recommends Elastic Channels as a starting point for many new applications. The **first lab uses Named Channels deliberately** to teach restart and replay. Successful Elastic append acknowledgements are useful, but a caller token for the future/callback is not a Named Channel source checkpoint.

### 1.3 Offsets, ordering, and the actual exactly-once contract

An application offset token is an opaque string to Snowflake, such as `20`, `log-3:280`, or a CDC position. The application defines ordering and how to seek. Do not compare numeric strings lexicographically (`"10"` sorts before `"9"`). Do not use a millisecond timestamp as a unique cursor. REST continuation tokens serve a different purpose: they sequence requests to the REST endpoint; the SDK manages protocol sequencing for callers.

For one Named Channel: assign **one logical source partition and one active owner**, submit in source order, wait for a bounded checkpoint, verify ingestion outcomes, and retain every source row still needed for recovery. On restart reopen the **same pipe and channel**, read Snowflake progress and any unresolved errors, and seek past already processed positions only after you know how rejected rows will be accounted for. On a reopen, uncommitted server-side buffers are discarded. Snowflake **does not** interpret a repeated application offset as an instruction to deduplicate a resend.

- If partition 0 ends at `124`, partition 1 at `68`, the checkpoint is a **vector** (`0:124, 1:68`), not `MAX=124`.
- Kafka's committed consumer position generally means **the next record to read**; a Snowflake token in this example identifies **the last processed record**. Name those fields differently. Kafka offsets can have gaps due to compaction, transaction/control records, and filtering.
- Two distinct source positions with the same business `event_id` still represent two inputs. Use source coordinates for transport identity; apply a separate domain rule for event identity, corrections, and versions.
- An inactive Named Channel and its offset can expire after **30 days**. A missing token after an outage is not permission to start at latest or earliest. Use a durable checkpoint and raw evidence, or replay into an isolated recovery target. Keep a durable, fenced lease per partition in multi-worker deployments; a new random channel name per restart defeats recovery.

### 1.4 Object choice, contracts, and other ingestion paths

| Decision | Good choice | Poor choice |
|---|---|---|
| Default pipe vs custom pipe | Default for named column mapping. Custom for one explicit, versioned projection or cast. The managed default is instantiated on demand and named `<TABLE>-STREAMING` | Adding a custom pipe solely to write a simple matching envelope. Putting non-replayable business logic into a pipe |
| `VARIANT` landing vs typed targets | `VARIANT` for raw replay and drift tolerance; typed schema when precision and validation must be stable | Treating `VARIANT` as validation, or forcing a volatile producer contract directly into a rigid serving table |
| JSON vs Avro / Protobuf | JSON for simple integration and inspection; registry-backed formats for compatibility policy, typed contracts, and often smaller transport | Assuming registry compatibility guarantees Snowflake type compatibility. Pre-create exact decimal precision, test logical types and tombstones |
| Transform in SDK vs pipe vs downstream | SDK attaches real source coordinates; pipe handles stable projection; downstream owns joins, corrections, and domain validation | Dropping fields in the only recoverable copy, or silently converting failures to `NULL` and calling them valid |
| SDK vs REST | SDK for supported runtime, buffering, retries and token handling; REST for bespoke integrations able to implement request sequencing, authentication and backpressure | Implementing a custom REST writer merely to avoid adding an SDK dependency |
| Standard vs Iceberg tables | Standard tables for this lab; consider Snowflake-managed Iceberg when openness is required and the needed capabilities are supported | Assuming format, type, evolution and telemetry support are identical |
| Pre-clustering | Benchmark it for a proven query/pruning problem and monitor maintenance costs | Turning it on before measuring actual clustering benefit or switching off automatic clustering blindly |
| File Snowpipe vs Streaming | Files already arrive and minutes suffice: [file auto-ingest](07_snowpipe_file_auto_ingest.md). Records and seconds matter: Streaming | Choosing Streaming just to make a source file pipeline more complex |
| Scheduled `COPY INTO` or `INSERT` | [`COPY INTO`](06_copy_into_batch_loading.md) for verified batches and backfill; regular SQL writes for simple, low-volume operational loads where their cost is acceptable | Row-by-row SQL at high volume, or expecting low-latency Streaming to give a batch completeness barrier |

## 2. Direct SDK lab: first load, restart, and a custom pipe

### 2.1 Access and local environment

Use an isolated account/schema and a supported machine. For the Python SDK use Python 3.9+ on a supported wheel platform; macOS wheels are for Apple Silicon; on Linux check the supported architecture and glibc (2.26+). Use the account endpoint in the profile. From the writer runtime, verify access to the account, discovered ingest host, and cloud upload endpoints; private networking also needs the matching DNS and outbound routes.

In a new scratch directory outside source control:

```bash
umask 077
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'snowpipe-streaming==1.10.0'
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out sdk_lab_key.p8
openssl pkey -in sdk_lab_key.p8 -pubout -out sdk_lab_key.pub
sed '/^-----/d' sdk_lab_key.pub | tr -d '\n'
printf '\n'
```

`venv` isolates the dependency; the pin fixes the SDK API used below. `umask` limits access to new files. The last two shell commands print the **public** key body for Snowflake. The PKCS#8 private key is unencrypted for this isolated lab only; do not copy it to a repository, terminal output, or connector config. In production use approved secret storage and rotation, or supported OAuth/workload identity where appropriate. SDK writes do not need a user warehouse; verification `SELECT`, admin DML, and downstream compute do.

Run in Snowsight with a role that can create roles, users and databases and grant the listed privileges (for an isolated lab an administrator can execute both setup blocks). Replace `<PUBLIC_KEY_BODY>` and use a separate analyst/provisioner identity for verification.

```sql
CREATE ROLE IF NOT EXISTS STREAM_LAB_WRITER;
CREATE USER IF NOT EXISTS STREAM_LAB_SDK
  TYPE = SERVICE
  DEFAULT_ROLE = STREAM_LAB_WRITER;
GRANT ROLE STREAM_LAB_WRITER TO USER STREAM_LAB_SDK;
ALTER USER STREAM_LAB_SDK SET RSA_PUBLIC_KEY = '<PUBLIC_KEY_BODY>';

CREATE DATABASE IF NOT EXISTS STREAM_LAB;
CREATE SCHEMA IF NOT EXISTS STREAM_LAB.RAW;
CREATE TABLE IF NOT EXISTS STREAM_LAB.RAW.SDK_ORDERS (
  INGESTED_AT TIMESTAMP_LTZ NOT NULL,
  DATA VARIANT NOT NULL,
  METADATA VARIANT NOT NULL
) ERROR_LOGGING = TRUE ROW_TIMESTAMP = TRUE;
CREATE TABLE IF NOT EXISTS STREAM_LAB.RAW.SDK_ORDERS_CUSTOM
  LIKE STREAM_LAB.RAW.SDK_ORDERS;
ALTER TABLE STREAM_LAB.RAW.SDK_ORDERS_CUSTOM SET ERROR_LOGGING = TRUE;
ALTER TABLE STREAM_LAB.RAW.SDK_ORDERS_CUSTOM SET ROW_TIMESTAMP = TRUE;

GRANT USAGE ON DATABASE STREAM_LAB TO ROLE STREAM_LAB_WRITER;
GRANT USAGE ON SCHEMA STREAM_LAB.RAW TO ROLE STREAM_LAB_WRITER;
GRANT INSERT ON TABLE STREAM_LAB.RAW.SDK_ORDERS TO ROLE STREAM_LAB_WRITER;
GRANT INSERT ON TABLE STREAM_LAB.RAW.SDK_ORDERS_CUSTOM TO ROLE STREAM_LAB_WRITER;
```

`USAGE` makes the namespaces accessible; `INSERT` authorizes writes, not reads. For the default pipe, don't grant schema-level `CREATE PIPE` merely to make the direct SDK work. `ERROR_LOGGING` captures supported server-side rejects; `ROW_TIMESTAMP` enables the commit clock. Check previously existing lab objects with `DESC TABLE`; `IF NOT EXISTS` does not fix a stale schema. For a strict security boundary, provision separate writer roles for the default and custom target.

Save this as `profile.json` in the scratch directory. `account` is the account identifier, `url` is the account endpoint, and `private_key_file` points to the local secret. The SDK selects the named role, not the role of your Snowsight session.

```json
{
  "account": "<org>-<account>",
  "url": "https://<org>-<account>.snowflakecomputing.com",
  "user": "STREAM_LAB_SDK",
  "role": "STREAM_LAB_WRITER",
  "private_key_file": "sdk_lab_key.p8"
}
```

### 2.2 A replayable source and a complete writer

Save as `orders.ndjson`. The physical line number is the lab's 1-based position. Append new lines only; never edit, reorder, truncate, or reuse a channel for a different source. In production the source would be an outbox, broker, or durable log, with independent identity/epoch and retention. The local file is **not** uploaded by this lab.

```jsonl
{"data":{"order_id":"ORD-1001","amount":125.5,"currency":"USD"},"metadata":{"event_id":"evt-001","event_type":"order_created","event_time":"2026-12-01T10:15:00Z","source":"checkout"}}
{"data":{"order_id":"ORD-1002","amount":19.0,"currency":"USD"},"metadata":{"event_id":"evt-002","event_type":"order_created","event_time":"2026-12-01T10:16:00Z","source":"checkout"}}
```

Save as `write_orders.py`. This is a deliberately conservative **single-owner writer**: one bounded outstanding window, async SDK appends, a commit/status check at each window, and explicit refusal of unexpected positions/errors. The inserted count must equal the token for this clean, dedicated channel because positions start at 1 and every line should insert one row. Do not carry that equality into a shared, filtered, or compacted source. A production writer needs a durable lease, independently stored reconciliation, source retention, and failure handling as in §5.

```python
import argparse
import json
import re
import time
from datetime import datetime, timezone
from pathlib import Path
from uuid import uuid4

from snowflake.ingest.streaming import StreamingIngestClient


def positive(value):
    number = int(value)
    if number < 1:
        raise argparse.ArgumentTypeError("must be >= 1")
    return number


def position(token):
    if token is None:
        return 0
    if not re.fullmatch(r"[1-9][0-9]*", token):
        raise RuntimeError(f"Unexpected offset token: {token!r}")
    return int(token)


def verify(status, expected):
    actual = position(status.latest_committed_offset_token)
    if (status.status_code, actual, status.rows_inserted_count, status.rows_error_count) != (
        "SUCCESS", expected, expected, 0
    ):
        raise RuntimeError(
            f"Unreconciled channel {status.channel_name}: expected={expected} "
            f"status={status.status_code} token={actual} inserted={status.rows_inserted_count} "
            f"errors={status.rows_error_count}; inspect ERROR_TABLE before resuming"
        )


def make_row(line, ordinal, source):
    value = json.loads(line)
    if not isinstance(value, dict):
        raise ValueError(f"{source}:{ordinal}: expected a JSON object")
    data, event = value.get("data"), value.get("metadata")
    if (
        not isinstance(data, dict)
        or not isinstance(event, dict)
        or not isinstance(event.get("event_id"), str)
        or not event["event_id"].strip()
    ):
        raise ValueError(f"{source}:{ordinal}: expected data, metadata and event_id")
    return {
        "INGESTED_AT": datetime.now(timezone.utc).isoformat(timespec="milliseconds"),
        "DATA": data,
        "METADATA": {"stream": source, "position": ordinal, "event": event},
    }


def run(args):
    client_options = {
        "client_name": f"orders-{uuid4().hex}",
        "db_name": "STREAM_LAB",
        "schema_name": "RAW",
        "profile_json": args.profile,
    }
    if args.target == "default":
        client = StreamingIngestClient.from_table(
            **client_options, table_name="SDK_ORDERS"
        )
    else:
        client = StreamingIngestClient(**client_options, pipe_name="SDK_PROJECT_ORDERS")
    with client:
        channel, initial = client.open_channel(args.channel)
        with channel:
            committed = position(initial.latest_committed_offset_token)
            verify(initial, committed)
            if committed and args.require_new:
                raise RuntimeError("Channel already has data; use a fresh sandbox channel")
            print(f"resume_after={committed}", flush=True)
            pending, sent, last_seen = 0, committed, 0
            start = time.monotonic()

            def checkpoint():
                channel.wait_for_commit(
                    lambda token: position(token) >= sent, timeout_seconds=120
                )
                verify(channel.get_channel_status(), sent)
                print(f"committed={sent}", flush=True)

            with args.input.open(encoding="utf-8") as records:
                for ordinal, line in enumerate(records, 1):
                    last_seen = ordinal
                    if ordinal <= committed:
                        continue
                    if args.until is not None and ordinal > args.until:
                        break
                    if args.rate is not None:
                        delay = start + (ordinal - committed - 1) / args.rate - time.monotonic()
                        if delay > 0:
                            time.sleep(delay)
                    row = make_row(line, ordinal, args.stream)
                    if args.target == "custom":
                        row = {"envelope": row}
                    channel.append_row(row, str(ordinal))
                    sent, pending = ordinal, pending + 1
                    if pending >= args.window:
                        checkpoint()
                        pending = 0
            if last_seen < committed:
                raise RuntimeError("Retained source ends before Snowflake checkpoint")
            if pending:
                checkpoint()
            print(f"appended={sent - committed} elapsed_s={time.monotonic() - start:.3f}")


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("input", type=Path)
    parser.add_argument("--target", choices=("default", "custom"), default="default")
    parser.add_argument("--profile", default="profile.json")
    parser.add_argument("--channel", default="SDK_ORDERS_DEMO_V1")
    parser.add_argument("--stream", default="sdk-orders-v1")
    parser.add_argument("--until", type=positive)
    parser.add_argument("--window", type=positive, default=128)
    parser.add_argument("--rate", type=positive, help="nominal offered rows/second")
    parser.add_argument("--require-new", action="store_true")
    run(parser.parse_args())
```

`from_table` selects the managed pipe. `open_channel` gives back the channel and server status; preserve the name. `append_row` submits asynchronously; native dictionaries land as `VARIANT` objects, unlike a JSON-encoded string. To batch a bounded group already fetched from a source, use `append_rows(rows, str(first), str(last))` with **both** bounds; the exact error position is not implied by the last token. Do not introduce a second large buffer for every live row. `wait_for_commit` is a checkpoint, not a per-record pacing mechanism. `--window` bounds outstanding rows in this simple writer; also bound bytes and age before using the pattern with heterogeneous payloads. Normal context-manager close is not used as success evidence.

### 2.3 Execute and verify

```bash
python write_orders.py orders.ndjson --until 1
python write_orders.py orders.ndjson
python write_orders.py orders.ndjson
```

Expected on a fresh channel: first run `resume_after=0`, `committed=1`, `appended=1`; second `resume_after=1`, `committed=2`, `appended=1`; third `resume_after=2`, `appended=0`. `--until` simulates a planned handoff; it is **not** a crash test. Run the following in a reader session with an existing warehouse:

```sql
SHOW PIPES IN SCHEMA STREAM_LAB.RAW;
SHOW CHANNELS IN PIPE STREAM_LAB.RAW."SDK_ORDERS-STREAMING";

SELECT METADATA:position::NUMBER AS source_position,
       DATA:order_id::STRING AS order_id,
       METADATA:event.event_id::STRING AS event_id,
       INGESTED_AT AS writer_handoff,
       METADATA$ROW_LAST_COMMIT_TIME AS snowflake_commit
FROM STREAM_LAB.RAW.SDK_ORDERS
WHERE METADATA:stream::STRING = 'sdk-orders-v1'
ORDER BY source_position;

SELECT METADATA:position::NUMBER AS source_position, COUNT(*) AS copies
FROM STREAM_LAB.RAW.SDK_ORDERS
WHERE METADATA:stream::STRING = 'sdk-orders-v1'
GROUP BY 1
HAVING COUNT(*) <> 1;
```

Expect exactly positions `1/2` for `ORD-1001/ORD-1002` and no duplicate groups. The last query alone cannot find missing offsets; compare to the known source range or expected identities. The default pipe may not be visible before the first successful ingest call.

### 2.4 Custom pipe: same contract, different input shape

Use a different table to avoid mixing writers during comparison. The explicit `COPY` column list fixes the projection order; `$1` is the incoming row, not a staged file. `OPERATE` is needed for the custom pipe in addition to table `INSERT`.

```sql
CREATE PIPE IF NOT EXISTS STREAM_LAB.RAW.SDK_PROJECT_ORDERS AS
COPY INTO STREAM_LAB.RAW.SDK_ORDERS_CUSTOM (INGESTED_AT, DATA, METADATA)
FROM (
  SELECT $1:envelope.INGESTED_AT::TIMESTAMP_LTZ,
         $1:envelope.DATA,
         $1:envelope.METADATA
  FROM TABLE(DATA_SOURCE(TYPE => 'STREAMING'))
);
GRANT OPERATE ON PIPE STREAM_LAB.RAW.SDK_PROJECT_ORDERS TO ROLE STREAM_LAB_WRITER;
```

```bash
python write_orders.py orders.ndjson --target custom \
  --channel SDK_CUSTOM_DEMO_V1 --stream sdk-custom-v1 --require-new
```

Check `SDK_ORDERS_CUSTOM` with the same SQL shape, filtering `sdk-custom-v1`. Expect the same two orders. **Good**: use default when the envelope already matches the target; custom when a stable projection has a clear owner. **Bad**: routing live traffic into both pipes for the same table and expecting offsets to deduplicate across pipes.

### 2.5 Alternative: direct Elastic writer

The following is a standalone smoke test using the same profile and `SDK_ORDERS` table. It sends a separate stream identity, so it is excluded from the Named Channel verification. Save as `elastic_smoke.py` and run `python elastic_smoke.py`. Waiting on every small group is appropriate for a smoke test, not the throughput design.

```python
from datetime import datetime, timezone
from uuid import uuid4

from snowflake.ingest.streaming import StreamingIngestClient

with StreamingIngestClient.from_table(
    "elastic-smoke", "STREAM_LAB", "RAW", "SDK_ORDERS", profile_json="profile.json"
) as client:
    event_id = f"elastic-{uuid4().hex}"
    future = client.get_elastic_channel().append_rows_with_wait([{
        "INGESTED_AT": datetime.now(timezone.utc).isoformat(timespec="milliseconds"),
        "DATA": {"order_id": "ORD-ELASTIC"},
        "METADATA": {"stream": "elastic-smoke", "event": {"event_id": event_id}},
    }], event_id)
    future.result(timeout=120)
    print(event_id)
```

Verify the printed `event_id` in Snowflake. For a real Elastic writer preserve a source-generated event ID across retries, keep a bounded set of pending futures, distinguish timeout from rejection, and implement idempotent downstream effects. A smoke-test UUID generated again on retry would not be a stable production ID.

### 2.6 Production solution 1: turn the direct example into an application writer

For a continuously running application, use your transactional outbox or a retained CDC source; do not treat an unflushed process buffer as durable. Give each source partition its own lease and stable channel name (including source/environment identity). Drain and checkpoint on ownership handoff, set bounded retry/backoff with jitter for transient failures, and fail closed for bad grants, persistent schema errors, missing source ranges or a lost lease. Reopen an invalidated channel only after writer ownership is re-established. Per partition:

```text
acquire fenced lease -> read durable source bounds + Snowflake status
-> reconcile previously processed/rejected positions -> seek
-> append in order, within byte/time/count budget -> read commit and error status
-> persist outcomes + next safe source cursor -> release/renew lease
```

The runnable writer shows the critical SDK calls and a bounded clean-source invariant. It intentionally stops rather than pretending to reconcile production failures without an incident store or source-specific seek protocol.

## 3. Production solution 2: Kafka or Confluent → Connector v4 → Snowflake

The connector is a **client of Snowpipe Streaming**, not a substitute for it. It reads a source record, associates the Kafka partition with a streaming channel, sends data and transport metadata to the appropriate streaming pipe, then coordinates Kafka and Snowflake progress. The two topics below route to two tables in one schema. A different schema or security boundary is usually a separate deployment. Run this only after the direct SDK lab makes the underlying objects and checkpoints familiar.

### 3.1 Producer envelope, Kafka record, and raw row

The producer publishes only the JSON value shown below (and supplies a Kafka key separately):

```json
{
  "data": {"order_id": "ORD-1001", "customer_id": "C-42", "amount": 125.5, "currency": "USD"},
  "metadata": {"event_id": "evt-kafka-001", "event_type": "order_created",
               "event_time": "2026-12-01T10:15:00Z", "source": "checkout"}
}
```

Kafka may store it at `topic=stream_lab_orders, partition=0, offset=124` with `CreateTime` (or broker `LogAppendTime`). The producer **cannot** embed an authoritative offset in the value before the broker assigns it. The connector contributes `RECORD_METADATA`; the pipe normalizes that struct. A resulting Snowflake row looks like this (the positions and timestamps are illustrative):

```json
{
  "INGESTED_AT": "2026-12-01T10:16:02.500Z",
  "DATA": {"order_id": "ORD-1001", "customer_id": "C-42", "amount": 125.5, "currency": "USD"},
  "METADATA": {
    "cluster": "lab-kafka-v1",
    "topic": "stream_lab_orders",
    "partition": 0,
    "offset": 124,
    "timestamp_ms": 1796120100000,
    "timestamp_type": "CreateTime",
    "event": {"event_id": "evt-kafka-001", "event_type": "order_created",
              "event_time": "2026-12-01T10:15:00Z", "source": "checkout"}
  }
}
```

`INGESTED_AT` comes from `SnowflakeConnectorPushTime` (buffer handoff); broker time and business `event_time` remain distinct. The `cluster` label is assigned by the deployment, not supplied by the producer. Do not reuse the label across unrelated clusters or recreated topic generations. Retain the source epoch explicitly before mixing data from multiple generations. Keys/headers can carry sensitive routing or personal data; project only allowlisted fields. Omitted metadata reduces billable input and exposure, but keep the coordinates needed to recover.

### 3.2 Provision Snowflake targets and custom pipes

Generate a **different** key pair using §2.1 with the `kafka_lab_key` basename. Provision these objects as an administrator in the same disposable lab. The connector identifies a custom pipe by the **mapped table name**, not an arbitrary suffix.

```sql
CREATE ROLE IF NOT EXISTS STREAM_LAB_KAFKA_WRITER;
CREATE USER IF NOT EXISTS STREAM_LAB_KAFKA
  TYPE = SERVICE
  DEFAULT_ROLE = STREAM_LAB_KAFKA_WRITER;
GRANT ROLE STREAM_LAB_KAFKA_WRITER TO USER STREAM_LAB_KAFKA;
ALTER USER STREAM_LAB_KAFKA SET RSA_PUBLIC_KEY = '<KAFKA_PUBLIC_KEY_BODY>';

CREATE TABLE IF NOT EXISTS STREAM_LAB.RAW.RAW_ORDERS LIKE STREAM_LAB.RAW.SDK_ORDERS;
CREATE TABLE IF NOT EXISTS STREAM_LAB.RAW.RAW_CUSTOMERS LIKE STREAM_LAB.RAW.SDK_ORDERS;
ALTER TABLE STREAM_LAB.RAW.RAW_ORDERS SET ERROR_LOGGING = TRUE;
ALTER TABLE STREAM_LAB.RAW.RAW_ORDERS SET ROW_TIMESTAMP = TRUE;
ALTER TABLE STREAM_LAB.RAW.RAW_CUSTOMERS SET ERROR_LOGGING = TRUE;
ALTER TABLE STREAM_LAB.RAW.RAW_CUSTOMERS SET ROW_TIMESTAMP = TRUE;

CREATE PIPE IF NOT EXISTS STREAM_LAB.RAW.RAW_ORDERS AS
COPY INTO STREAM_LAB.RAW.RAW_ORDERS (INGESTED_AT, DATA, METADATA)
FROM (
  SELECT TO_TIMESTAMP_LTZ($1:RECORD_METADATA.SnowflakeConnectorPushTime::NUMBER, 3),
         $1:data,
         OBJECT_CONSTRUCT(
           'cluster', 'lab-kafka-v1',
           'topic', $1:RECORD_METADATA.topic::STRING,
           'partition', $1:RECORD_METADATA.partition::NUMBER,
           'offset', $1:RECORD_METADATA.offset::NUMBER,
           'timestamp_ms', NVL($1:RECORD_METADATA.CreateTime::NUMBER,
                               $1:RECORD_METADATA.LogAppendTime::NUMBER),
           'timestamp_type', CASE
             WHEN $1:RECORD_METADATA.CreateTime IS NOT NULL THEN 'CreateTime'
             WHEN $1:RECORD_METADATA.LogAppendTime IS NOT NULL THEN 'LogAppendTime'
           END,
           'event', $1:metadata
         )
  FROM TABLE(DATA_SOURCE(TYPE => 'STREAMING'))
);

CREATE PIPE IF NOT EXISTS STREAM_LAB.RAW.RAW_CUSTOMERS AS
COPY INTO STREAM_LAB.RAW.RAW_CUSTOMERS (INGESTED_AT, DATA, METADATA)
FROM (
  SELECT TO_TIMESTAMP_LTZ($1:RECORD_METADATA.SnowflakeConnectorPushTime::NUMBER, 3),
         $1:data,
         OBJECT_CONSTRUCT(
           'cluster', 'lab-kafka-v1',
           'topic', $1:RECORD_METADATA.topic::STRING,
           'partition', $1:RECORD_METADATA.partition::NUMBER,
           'offset', $1:RECORD_METADATA.offset::NUMBER,
           'timestamp_ms', NVL($1:RECORD_METADATA.CreateTime::NUMBER,
                               $1:RECORD_METADATA.LogAppendTime::NUMBER),
           'timestamp_type', CASE
             WHEN $1:RECORD_METADATA.CreateTime IS NOT NULL THEN 'CreateTime'
             WHEN $1:RECORD_METADATA.LogAppendTime IS NOT NULL THEN 'LogAppendTime'
           END,
           'event', $1:metadata
         )
  FROM TABLE(DATA_SOURCE(TYPE => 'STREAMING'))
);

GRANT USAGE ON DATABASE STREAM_LAB TO ROLE STREAM_LAB_KAFKA_WRITER;
GRANT USAGE ON SCHEMA STREAM_LAB.RAW TO ROLE STREAM_LAB_KAFKA_WRITER;
GRANT INSERT ON TABLE STREAM_LAB.RAW.RAW_ORDERS TO ROLE STREAM_LAB_KAFKA_WRITER;
GRANT INSERT ON TABLE STREAM_LAB.RAW.RAW_CUSTOMERS TO ROLE STREAM_LAB_KAFKA_WRITER;
GRANT OPERATE ON PIPE STREAM_LAB.RAW.RAW_ORDERS TO ROLE STREAM_LAB_KAFKA_WRITER;
GRANT OPERATE ON PIPE STREAM_LAB.RAW.RAW_CUSTOMERS TO ROLE STREAM_LAB_KAFKA_WRITER;
```

The explicit numeric cast before `TO_TIMESTAMP_LTZ(..., 3)` treats the input as epoch **milliseconds**, not an implicit `VARIANT` conversion. `OBJECT_CONSTRUCT` omits SQL-null entries; missing transport fields must be detected downstream, not defaulted to offset zero. The same custom projection is shown twice so the routing rule is visible; manage equivalent DDL through one versioned deployment template if you have many datasets. `NOT NULL` catches a missing `data` but does not validate the business object or every metadata key. Use separate contract checks downstream. No automatic table/pipe creation or schema evolution privilege is needed for these pre-created custom routes.

### 3.3 Install and configure a self-managed deployment

This example assumes a running Kafka broker (fresh non-compacted lab topics) and distributed Kafka Connect workers, for example a compatible Apache Kafka 3.7.2 distribution. In an existing cluster follow the worker's package/install policy; install the official **v4.3.1 distribution with its matching dependencies on every worker**. For the Confluent Platform use the matching vendor package, configure `plugin.path`, and restart the workers before deployment. For OSS use the vendor's [JAR and dependency instructions](https://docs.snowflake.com/en/user-guide/kafka-connector/setup-kafka). Check plugin discovery before continuing; connector class discovery alone is not a version check.

For a local Kafka 3.7.x KRaft sandbox, unpack the Apache distribution, make sure `config/kraft/server.properties` points to a new **lab-only** log directory and the expected localhost listeners, then run from that distribution:

```bash
LAB_CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)
bin/kafka-storage.sh format -t "$LAB_CLUSTER_ID" -c config/kraft/server.properties
bin/kafka-server-start.sh config/kraft/server.properties
```

`format` initializes a **new broker's storage**; don't run it against an existing cluster/data directory. Leave the broker running in its own terminal. Put the connector distribution and matching dependencies in a dedicated absolute plugin directory on the worker. For a single local distributed worker copy `config/connect-distributed.properties` to `config/connect-stream-lab.properties` and set these entries (do not duplicate existing keys):

```properties
bootstrap.servers=localhost:9092
listeners=http://127.0.0.1:8083
group.id=stream-lab-connect-workers
config.storage.topic=stream-lab-connect-configs
offset.storage.topic=stream-lab-connect-offsets
status.storage.topic=stream-lab-connect-status
config.storage.replication.factor=1
offset.storage.replication.factor=1
status.storage.replication.factor=1
key.converter=org.apache.kafka.connect.storage.StringConverter
value.converter=org.apache.kafka.connect.json.JsonConverter
plugin.path=/absolute/path/to/worker-plugins
config.providers=env
config.providers.env.class=org.apache.kafka.common.config.provider.EnvVarConfigProvider
config.providers.env.param.allowlist.pattern=^STREAM_LAB_KAFKA_KEY$
```

The worker group coordinates Connect workers, not sink-consumer offsets. Use durable, properly replicated Connect internal topics in production; the `1` settings are for one disposable broker. Set `STREAM_LAB_KAFKA_KEY` in **the worker's startup environment on every worker** or use a platform secret manager configured in all workers. The connector expects the documented PKCS#8 key representation (e.g. the Base64 PKCS#8 body); do not put the value in JSON or print it. `config.providers` is a comma-separated list; extend it if your workers already use other providers. A shell export on the machine sending the REST request does not change a running worker. Protect the Connect REST API and broker internal topics, and do not expose configuration dumps.

```bash
# Start in a second terminal with the worker secret already injected.
bin/connect-distributed.sh config/connect-stream-lab.properties
```

Add Kafka's `bin` to `PATH` or run the commands below with the `bin/` prefix. `curl` and `jq` inspect the local REST API. An empty plugin response is not readiness: verify the plugin is installed and restart the worker with the correct `plugin.path`.

```bash
export BOOTSTRAP=localhost:9092
export CONNECT=http://localhost:8083
for topic in stream_lab_orders stream_lab_customers stream_lab_dlq; do
  kafka-topics.sh --bootstrap-server "$BOOTSTRAP" --create --if-not-exists \
    --topic "$topic" --partitions 2 --replication-factor 1
done
curl -fsS "$CONNECT/connector-plugins" |
  jq '.[] | select(.class == "com.snowflake.kafka.connector.SnowflakeStreamingSinkConnector")'
```

The loop creates dedicated topics with two partitions and lab replication `1`; use your production fault-domain/replication and retention policy instead. Local REST is shown only for a trusted lab. Add Kafka `--command-config`/`--producer.config` or `--consumer.config` and TLS/auth on managed brokers. The Connect principal needs read access to source topics/group and permission to produce to the DLQ; pre-create the DLQ with approved retention, ACLs and replication.

Save as `stream_lab_v4.json`. Replace only the Snowflake hostname. `PUT /connectors/<name>/config` takes the **flat config**, not `{"name":...,"config":...}`.

```json
{
  "connector.class": "com.snowflake.kafka.connector.SnowflakeStreamingSinkConnector",
  "tasks.max": "2",
  "topics": "stream_lab_orders,stream_lab_customers",
  "snowflake.topic2table.map": "stream_lab_orders:RAW_ORDERS,stream_lab_customers:RAW_CUSTOMERS",
  "snowflake.url.name": "https://<org>-<account>.snowflakecomputing.com",
  "snowflake.user.name": "STREAM_LAB_KAFKA",
  "snowflake.private.key": "${env:STREAM_LAB_KAFKA_KEY}",
  "snowflake.database.name": "STREAM_LAB",
  "snowflake.schema.name": "RAW",
  "snowflake.role.name": "STREAM_LAB_KAFKA_WRITER",
  "value.converter": "org.apache.kafka.connect.json.JsonConverter",
  "value.converter.schemas.enable": "false",
  "key.converter": "org.apache.kafka.connect.storage.StringConverter",
  "snowflake.enable.schematization": "true",
  "snowflake.validation": "server_side",
  "snowflake.streaming.validate.compatibility.with.classic": "false",
  "snowflake.metadata.all": "true",
  "behavior.on.null.values": "IGNORE",
  "errors.tolerance": "none",
  "errors.log.enable": "true",
  "errors.log.include.messages": "false",
  "errors.deadletterqueue.topic.name": "stream_lab_dlq",
  "errors.deadletterqueue.context.headers.enable": "true",
  "errors.deadletterqueue.topic.replication.factor": "1"
}
```

| Knob | Why this value | Alternative / downside |
|---|---|---|
| `topics`, `topic2table.map` | Explicit allowlist and deterministic routing to the matching table/pipe | Regex is useful for managed onboarding, but an overly broad regex can ingest the DLQ or unintended topics. A single config targets one schema |
| `tasks.max=2` | Start with two tasks for four source partitions | More tasks cannot split one hot partition; they consume process resources. Scale workers and measure CPU, heap/off-heap memory and rebalance pauses |
| JSON converter + `schemas.enable=false` | Consume bare JSON values in the lab | Avro/Protobuf needs compatible converters, Schema Registry access and contract checks; precision evolution must be verified |
| `schematization=true`, `server_side` | Send top-level fields to the custom pipe; validation runs in Snowflake | `schematization=false` is a legacy-shaped `RECORD_CONTENT`/`RECORD_METADATA` landing strategy, not this custom projection. `client_side` requires the default pipe; it is an option when client-detected type rejects must reach DLQ |
| `validate.compatibility.with.classic=false` | New v4 deployment with a fresh source/target | A migration may need vendor-supported classic compatibility and offset migration. Don't transplant a new-install setting into a cutover |
| `metadata.all=true`, `IGNORE` | Preserve source coordinates; ignore tombstones in this **event** demo | For compacted CDC, an ignored tombstone may mean a lost delete. Model delete semantics explicitly. Allowlist metadata as needed |
| `errors.tolerance=none`, DLQ | Start fail-closed for this contract; configure reject evidence and notice | `all` continues; without the right DLQ/error tables and reconciliation it can lose bad records. Server row errors do not go to Kafka DLQ, even with its name set |

```bash
curl -fsS -X PUT -H 'Content-Type: application/json' \
  --data-binary @stream_lab_v4.json "$CONNECT/connectors/STREAM_LAB_V4/config" \
  -o /dev/null
curl -fsS "$CONNECT/connectors/STREAM_LAB_V4/status" |
  jq '{connector: .connector.state, tasks: [.tasks[] | {id,state}]}'

printf '%s\n' \
  '{"data":{"order_id":"ORD-1001","customer_id":"C-42","amount":125.5},"metadata":{"event_id":"evt-kafka-001","event_type":"order_created","event_time":"2026-12-01T10:15:00Z","source":"checkout"}}' |
  kafka-console-producer.sh --bootstrap-server "$BOOTSTRAP" --topic stream_lab_orders
printf '%s\n' \
  '{"data":{"customer_id":"C-42","tier":"STANDARD"},"metadata":{"event_id":"evt-customer-001","event_type":"customer_created","event_time":"2026-12-01T10:15:02Z","source":"crm"}}' |
  kafka-console-producer.sh --bootstrap-server "$BOOTSTRAP" --topic stream_lab_customers
```

Wait for connector/tasks to be `RUNNING`; that proves assignment, not delivery. The producer CLI's default partitioning does **not** prove both partitions work. For a partition-specific test, use a producer library that sets partitions explicitly, or set route keys and verify broker partition metadata before claiming coverage. For example, with the `confluent-kafka` dependency used in §4:

```bash
python -m pip install confluent-kafka
python - <<'PY'
import json
import os
from confluent_kafka import Producer

producer = Producer({"bootstrap.servers": os.environ["BOOTSTRAP"]})
outcomes = []
for p in (0, 1):
    envelope = {
        "data": {"order_id": f"ORD-P{p}"},
        "metadata": {"event_id": f"evt-partition-{p}", "source": "lab"},
    }
    producer.produce(
        "stream_lab_orders", json.dumps(envelope).encode(), partition=p,
        on_delivery=lambda err, msg: outcomes.append((err, msg.partition(), msg.offset())),
    )
if producer.flush(30) or len(outcomes) != 2 or any(e for e, _, _ in outcomes):
    raise SystemExit(f"Producer did not confirm both writes: {outcomes!r}")
print([(p, o) for _, p, o in sorted(outcomes, key=lambda outcome: outcome[1])])
PY
```

```sql
SELECT 'ORDERS' AS target, DATA:order_id::STRING AS id,
       METADATA:topic::STRING AS topic,
       METADATA:partition::NUMBER AS partition_no,
       METADATA:offset::NUMBER AS source_offset,
       METADATA:timestamp_ms::NUMBER AS timestamp_ms,
       METADATA:event.event_id::STRING AS event_id
FROM STREAM_LAB.RAW.RAW_ORDERS
UNION ALL
SELECT 'CUSTOMERS', DATA:customer_id::STRING, METADATA:topic::STRING,
       METADATA:partition::NUMBER, METADATA:offset::NUMBER,
       METADATA:timestamp_ms::NUMBER, METADATA:event.event_id::STRING
FROM STREAM_LAB.RAW.RAW_CUSTOMERS
ORDER BY 1, 4, 5;
```

Expect the right target and event ID for each message and the reported partition offsets for the two explicit test records (not hardcoded offsets). Check bad/missing identities and duplicate groups (§5) before trusting counts. In a sandbox, pause/resume the connector without changing the name, produce a new event while paused, then verify the exact new source identity and that previous rows were not duplicated. Use the actual Kafka consumer group reported by the deployment; do not reset group offsets to force replay against an active channel.

```bash
curl -fsS -X PUT "$CONNECT/connectors/STREAM_LAB_V4/pause" -o /dev/null
# Wait for PAUSED, then publish a fresh event with a new event_id.
curl -fsS -X PUT "$CONNECT/connectors/STREAM_LAB_V4/resume" -o /dev/null
curl -fsS "$CONNECT/connectors/STREAM_LAB_V4/status" | jq '.tasks[] | {id,state}'
```

**Confluent choice.** Self-managed Kafka Connect can consume from Confluent Kafka using its broker credentials/network route. On Confluent Cloud, consult the v4 support note and use the documented custom-plugin path when v4 is not offered as a fully managed connector. The fully managed Snowflake sink's `SNOWPIPE_STREAMING` label alone does not establish v4/high-performance behavior. Verify release, config surface, error routing, offset tooling, pricing and private networking before choosing it; never paste self-managed worker config into the managed control plane.

## 4. Production solution 3: Streaming for live + object storage for recovery

```text
Kafka orders ─┬─ live connector consumer group ──→ Streaming ──→ RAW_ORDERS
              └─ independent archive group ────→ private S3 objects + manifest
                                                          │
                                                          ▼
                         operator-approved exact COPY → replay table → reconcile
                                                          │
                                                          ▼
                                         serialized insert-only MERGE → serving
```

Keep the live path from §3 unchanged. The archive has a different group, independent checkpoint and error alarm. A replay uses an explicit run/window and a **separate target**; it never rewinds the live group or reopens live channels with an older source position. This example uses S3; with Azure Blob use private storage, a storage integration and immutable conditional creation there, following the [Azure delivery guide](03_hands_on_azure_blob_delivery.md) and [stage setup](04_stage_and_storage_integration.md).

### 4.1 Archive writer and durable source coordinates

For the sandbox run this minimal archive worker against the same broker with an **empty, private sandbox prefix** and a separate group. It archives `stream_lab_orders` only; repeat with a separate configuration if customers need the same retention. The role needs `s3:PutObject` and `s3:GetObject` on the specific prefix; use workload credentials, not embedded keys. The recovery reader uses a separate principal. Set bucket encryption, public access block, lifecycle, audit and (if needed) immutability/retention policies before running. For production enable a durable audit and prevent other writers from overwriting these keys.

```bash
python -m pip install boto3 confluent-kafka
export BOOTSTRAP=localhost:9092
export ARCHIVE_BUCKET='replace-with-private-lab-bucket'
```

Replace the placeholder with your actual bucket name **before running**. Pin and lock these two dependencies for a deployed worker. Save as `archive_orders.py`:

```python
import base64
import json
import os

import boto3
from botocore.exceptions import ClientError
from confluent_kafka import Consumer, KafkaException, TIMESTAMP_CREATE_TIME, TIMESTAMP_LOG_APPEND_TIME


def b64(value):
    return None if value is None else base64.b64encode(value).decode("ascii")


def put_once(s3, bucket, key, body):
    try:
        s3.put_object(
            Bucket=bucket, Key=key, Body=body,
            ContentType="application/json", IfNoneMatch="*",
        )
    except ClientError as error:
        if error.response["ResponseMetadata"]["HTTPStatusCode"] != 412:
            raise
        existing = s3.get_object(Bucket=bucket, Key=key)["Body"]
        try:
            if existing.read() != body:
                raise RuntimeError(f"Different record already occupies {key}") from error
        finally:
            existing.close()


bucket = os.environ["ARCHIVE_BUCKET"]
consumer = Consumer({
    "bootstrap.servers": os.environ["BOOTSTRAP"],
    "group.id": "stream-lab-archive-v1",
    "enable.auto.commit": False,
    "enable.auto.offset.store": False,
    "auto.offset.reset": "earliest",
    "isolation.level": "read_committed",
})
s3 = boto3.client("s3")
try:
    consumer.subscribe(["stream_lab_orders"])
    while True:
        msg = consumer.poll(1)
        if msg is None:
            continue
        if msg.error():
            raise KafkaException(msg.error())
        timestamp_type, timestamp_ms = msg.timestamp()
        record = {
            "cluster": "lab-kafka-v1", "topic": msg.topic(),
            "partition": msg.partition(), "offset": msg.offset(),
            "timestamp_ms": timestamp_ms if timestamp_ms >= 0 else None,
            "timestamp_type": {
                TIMESTAMP_CREATE_TIME: "CreateTime",
                TIMESTAMP_LOG_APPEND_TIME: "LogAppendTime",
            }.get(timestamp_type),
            "key_b64": b64(msg.key()), "value_b64": b64(msg.value()),
            "headers": [[name, b64(value)] for name, value in (msg.headers() or [])],
        }
        key = (
            f"stream-lab/{record['cluster']}/{msg.topic()}/"
            f"p{msg.partition()}/{msg.offset():020d}.json"
        )
        body = json.dumps(record, sort_keys=True, separators=(",", ":")).encode()
        put_once(s3, bucket, key, body)
        committed = consumer.commit(message=msg, asynchronous=False)
        if not committed:
            raise RuntimeError(f"No Kafka commit acknowledgement for {key}")
        for result in committed:
            if result.error is not None:
                raise KafkaException(result.error)
        print(f"archived {key}", flush=True)
finally:
    consumer.close()
```

This preserves the original **bytes**, including malformed JSON, tombstones, keys and headers; it archives broker metadata separately without changing the source record. Object identity is cluster/topic/partition/offset; on broker or topic recreation use a new epoch/prefix. If the object was written but the Kafka commit failed, a retry verifies byte-for-byte equality before it can commit. A conflicting object or rejected conditional write other than a confirmed identical pre-existing object stops the worker. Use a supervisor with bounded retries, timeouts and an alert on repeated failure; do not retry permanent authorization failures forever.

`earliest` is for the fresh lab group only. In production record the expected start for each partition, require an explicit bootstrap/reset policy, compare the earliest available broker position to your durable checkpoint, and page if Kafka retention has removed needed source data. The example uses one object and one synchronous commit per record for clarity: **good** for demonstrating durability, **bad** for a large pipeline. A production archive should group records by source partition, publish immutable compressed files and an exact manifest, then acknowledge only after durable publication. Tune rotation by size/time, test rebalance and replay, keep lag below the source retention window, and verify object identity against an independent expectation. See the [object storage guide](01_files_in_object_storage.md).

### 4.2 Replay only an approved window, then publish once

Run `python archive_orders.py`, publish at least one valid order from §3, and record the precise paths printed by the worker. For the simplest example use one printed path, such as `lab-kafka-v1/stream_lab_orders/p0/00000000000000000000.json` **relative to** `stream-lab/`. It might be a different partition/offset in your run. In a real incident freeze a manifest (keys, source coordinates, expected records/bytes and validation outcomes) before load.

Provision an S3 storage integration with `STORAGE_ALLOWED_LOCATIONS` restricted to `s3://<bucket>/stream-lab/`, then complete the AWS trust and bucket policy steps in the [stage guide](04_stage_and_storage_integration.md). Below, replace `<bucket>` and use the resulting integration name. Give the incident role only the stage/integration and table privileges required for the replay, separate from the live writer.

```sql
CREATE SCHEMA IF NOT EXISTS STREAM_LAB.RECOVERY;
CREATE STAGE IF NOT EXISTS STREAM_LAB.RECOVERY.ORDERS_ARCHIVE
  URL = 's3://<bucket>/stream-lab/'
  STORAGE_INTEGRATION = STREAM_LAB_ARCHIVE_S3_INT;
CREATE TABLE STREAM_LAB.RECOVERY.ORDERS_CASE_001 (
  ARCHIVE_RECORD VARIANT NOT NULL
);
CREATE TABLE IF NOT EXISTS STREAM_LAB.RECOVERY.ORDER_EVENTS (
  CLUSTER_ID STRING NOT NULL,
  TOPIC STRING NOT NULL,
  PARTITION_NO NUMBER NOT NULL,
  SOURCE_OFFSET NUMBER NOT NULL,
  DATA VARIANT NOT NULL,
  EVENT_METADATA VARIANT NOT NULL,
  FIRST_PUBLISHED_AT TIMESTAMP_LTZ NOT NULL
);

COPY INTO STREAM_LAB.RECOVERY.ORDERS_CASE_001
FROM @STREAM_LAB.RECOVERY.ORDERS_ARCHIVE
FILES = ('lab-kafka-v1/stream_lab_orders/p0/00000000000000000000.json')
FILE_FORMAT = (TYPE = JSON)
ON_ERROR = ABORT_STATEMENT;
```

`FILES` pins the inputs; no `FORCE=TRUE`, prefix-wide replay, or implicit overlap with the live writer. Here `ABORT_STATEMENT` is **file `COPY INTO`**, not a streaming pipe setting. `COPY` validates the archive structure, not the decoded application message. Compare the output to the frozen manifest. After that, materialize candidates in the **same SQL session**:

```sql
USE SCHEMA STREAM_LAB.RECOVERY;
CREATE TEMP TABLE ORDERS_CASE_001_CANDIDATES AS
WITH decoded AS (
  SELECT ARCHIVE_RECORD:cluster::STRING AS CLUSTER_ID,
         ARCHIVE_RECORD:topic::STRING AS TOPIC,
         TRY_TO_NUMBER(ARCHIVE_RECORD:partition::STRING) AS PARTITION_NO,
         TRY_TO_NUMBER(ARCHIVE_RECORD:offset::STRING) AS SOURCE_OFFSET,
         TRY_PARSE_JSON(
           TRY_BASE64_DECODE_STRING(ARCHIVE_RECORD:value_b64::STRING)
         ) AS ENVELOPE
  FROM STREAM_LAB.RECOVERY.ORDERS_CASE_001
)
SELECT CLUSTER_ID, TOPIC, PARTITION_NO, SOURCE_OFFSET,
       ENVELOPE:data AS DATA, ENVELOPE:metadata AS EVENT_METADATA
FROM decoded;

SELECT *
FROM ORDERS_CASE_001_CANDIDATES
WHERE CLUSTER_ID IS DISTINCT FROM 'lab-kafka-v1'
   OR TOPIC IS DISTINCT FROM 'stream_lab_orders'
   OR PARTITION_NO IS NULL OR PARTITION_NO < 0
   OR SOURCE_OFFSET IS NULL OR SOURCE_OFFSET < 0
   OR NOT COALESCE(IS_OBJECT(DATA), FALSE)
   OR NOT COALESCE(IS_OBJECT(EVENT_METADATA), FALSE)
   OR NULLIF(TRIM(EVENT_METADATA:event_id::STRING), '') IS NULL;

SELECT CLUSTER_ID, TOPIC, PARTITION_NO, SOURCE_OFFSET, COUNT(*) AS COPIES
FROM ORDERS_CASE_001_CANDIDATES
GROUP BY 1, 2, 3, 4
HAVING COUNT(*) > 1;
```

Stop if any row is invalid, an identity repeats, the source range differs from the intended manifest, or a proposed row conflicts with an existing serving row. `TRY_*` is used only to **surface** errors in this quarantine check; it is not permission to insert partial rows. Compare `DATA` and `EVENT_METADATA` for any existing key and resolve conflicts explicitly (they may be corrections). A production orchestrator must enforce these checks, persist evidence and serialize writers that publish into `ORDER_EVENTS`; standard-table constraints alone do not close a concurrent insert race.

```sql
SELECT s.CLUSTER_ID, s.TOPIC, s.PARTITION_NO, s.SOURCE_OFFSET
FROM ORDERS_CASE_001_CANDIDATES s
JOIN STREAM_LAB.RECOVERY.ORDER_EVENTS t
  USING (CLUSTER_ID, TOPIC, PARTITION_NO, SOURCE_OFFSET)
WHERE s.DATA IS DISTINCT FROM t.DATA
   OR s.EVENT_METADATA IS DISTINCT FROM t.EVENT_METADATA;

-- Only after all checks pass and no other serving writer is active:
MERGE INTO STREAM_LAB.RECOVERY.ORDER_EVENTS t
USING ORDERS_CASE_001_CANDIDATES s
ON  t.CLUSTER_ID = s.CLUSTER_ID AND t.TOPIC = s.TOPIC
AND t.PARTITION_NO = s.PARTITION_NO AND t.SOURCE_OFFSET = s.SOURCE_OFFSET
WHEN NOT MATCHED THEN INSERT (
  CLUSTER_ID, TOPIC, PARTITION_NO, SOURCE_OFFSET, DATA, EVENT_METADATA, FIRST_PUBLISHED_AT
) VALUES (
  s.CLUSTER_ID, s.TOPIC, s.PARTITION_NO, s.SOURCE_OFFSET,
  s.DATA, s.EVENT_METADATA, CURRENT_TIMESTAMP()
);
```

To share the serving target with live data, use the same validated identity and insert-only contract for live candidates: project `METADATA:cluster/topic/partition/offset`, `DATA`, and `METADATA:event` from `RAW_ORDERS` and feed the same serialized publisher. Never use Kafka offset alone as the `MERGE` key or update an existing event merely because replay arrived later. On the first approved replay of one event expect one insert; rerunning the merge with unchanged candidates must insert zero. Treat a correction as an explicit versioned domain event and keep transport provenance. Archive replay has a longer RTO than live ingestion; rehearse it before shortening Kafka retention.

## 5. Error handling, repair and completeness

### 5.1 What gets accepted and what gets quarantined?

| Failure boundary | What you will see | Action and trade-off |
|---|---|---|
| Application payload / JSON parsing before SDK append | Source error and no append for that record; prior pending rows may still commit | Keep the source, record its identity, and either halt or durably quarantine before marking it handled. Don't edit a live immutable source in place |
| Kafka converter can't deserialize | Connect logs and configured Kafka DLQ, subject to delivery limits | Check original topic/partition/offset and DLQ write/ACL health. v4 documents at-most-once handling for invalid records; Kafka retention and independent reconciliation are still necessary |
| Kafka client-side validation rejects supported inputs | Connector failure or DLQ based on policy; requires the default pipe for client-side checks | Useful when rejects must be reported before ingestion. Costs worker resources; doesn't route server rejects to Kafka DLQ |
| Snowflake schema, cast or constraint rejects | Valid rows can commit; error counts and supported payloads in the target `ERROR_TABLE` if enabled | `ON_ERROR=CONTINUE` is the high-performance behavior; no streaming `SKIP_FILE` or atomic abort. Stop further submissions if policy requires it; stopping does not roll back earlier rows |
| Timeout, backpressure, network loss | Outcome can be unknown; a timeout alone doesn't prove no insert | Retry transient work with bounded backoff/jitter only after recovering the channel/cursor as appropriate. Re-read status, never blindly resubmit the same window |
| Rebalance or lost lease | New owner can supersede/invalidate old channel activity | Fence old writer, reconcile last processed position and resume with the same stable channel. Do not retry ownership errors in a loop |
| Retention gap, missing token, bad grants | Source bounds or status don't agree; new opens/appends may fail | Stop, page, and rebuild from the durable source/archived evidence or restore rights. Do not switch silently to `latest` |

Use the strict path for ledgers and regulated flows: durable raw/outbox, validate producer contract early, stop or quarantine on error, and **withhold downstream publication** until you've reconciled expected identities. For high-volume dashboards, allowing unrelated valid events to proceed can be better, but only with a monitored quarantine and a repair SLA. Use counters to detect an incident, original source positions to prove completeness, and status/row outcomes to resolve ambiguous timeouts.

```sql
SELECT TIMESTAMP, ERROR_CODE,
       ERROR_METADATA:details:pipe_name::STRING AS pipe_name,
       ERROR_METADATA:details:channel_name::STRING AS channel_name,
       ERROR_METADATA:details:offset_token_lower_bound::STRING AS lower_token,
       ERROR_METADATA:details:offset_token_upper_bound::STRING AS upper_token,
       ERROR_METADATA:error_message::STRING AS error_message
FROM ERROR_TABLE(STREAM_LAB.RAW.RAW_ORDERS)
WHERE ERROR_METADATA:service::STRING = 'snowpipe_streaming'
  AND TIMESTAMP >= DATEADD('hour', -2, CURRENT_TIMESTAMP())
ORDER BY TIMESTAMP DESC;
```

Run as the table owner or an explicitly authorized error reader according to [DML error logging access control](https://docs.snowflake.com/en/user-guide/data-load-overview#label-data-load-overview-dml-error-logging). For a specific incident, inspect `ERROR_DATA:"$1"` only in a restricted session; it can contain the **original** unredacted input, even when the pipe drops those fields. Error logging has coverage/size limits; the lower and upper tokens bound a rowset, not necessarily one bad offset. Restrict retention and never put raw error payloads into pager messages.

### 5.2 Reconciliation queries

First catch missing/invalid coordinates; grouping by `NULL` is not a substitute. To recover a Kafka range, obtain the expected coordinates from an independent consumer/archive manifest (use half-open windows such as `[120, 130)`). **Do not** manufacture all integers between Kafka `MIN` and `MAX`. The following illustrative expected set contains offsets `124` and `127`; the omitted offsets are not assumed lost.

```sql
SELECT INGESTED_AT, METADATA:event.event_id::STRING AS event_id
FROM STREAM_LAB.RAW.RAW_ORDERS
WHERE METADATA:cluster::STRING IS NULL
   OR METADATA:topic::STRING IS NULL
   OR TRY_TO_NUMBER(METADATA:partition::STRING) IS NULL
   OR TRY_TO_NUMBER(METADATA:offset::STRING) IS NULL;

WITH expected AS (
  SELECT column1 AS partition_no, column2 AS source_offset
  FROM VALUES (0, 124), (0, 127)
), actual AS (
  SELECT METADATA:partition::NUMBER AS partition_no,
         METADATA:offset::NUMBER AS source_offset,
         COUNT(*) AS copies
  FROM STREAM_LAB.RAW.RAW_ORDERS
  WHERE METADATA:cluster::STRING = 'lab-kafka-v1'
    AND METADATA:topic::STRING = 'stream_lab_orders'
    AND METADATA:partition::NUMBER = 0
    AND METADATA:offset::NUMBER BETWEEN 124 AND 127
  GROUP BY 1, 2
)
SELECT COALESCE(e.partition_no, a.partition_no) AS partition_no,
       COALESCE(e.source_offset, a.source_offset) AS source_offset,
       CASE
         WHEN e.source_offset IS NULL THEN 'UNEXPECTED'
         WHEN a.source_offset IS NULL THEN 'MISSING'
         WHEN a.copies <> 1 THEN 'DUPLICATE'
       END AS issue
FROM expected e
FULL OUTER JOIN actual a USING (partition_no, source_offset)
WHERE e.source_offset IS NULL OR a.source_offset IS NULL OR a.copies <> 1;
```

For production add a bounded scope to the invalid-identity scan (commit window / dataset cycle), persist the evidence before Snowflake history expires, and persist the `expected` set with the incident. A release rule might require `expected = inserted + approved_quarantine` with every disposition tied to an identity, plus an explicit policy whether quarantine permits publication at all. For event-time completeness use a per-source watermark or independent delivery expectation, an allowed-lateness interval and a correction policy. Never derive completeness from `MAX(event_time)` alone.

## 6. Production observability, alerting and SLOs

### 6.1 Collect three different viewpoints

| Viewpoint | Collect | Blind spot |
|---|---|---|
| Source | Broker end vs consumer next-position, oldest recoverable/pending record age, source availability, expected producer heartbeat | A group can report lag zero while the source is broken |
| Sink | SDK/connector status, fresh committed tokens, parsed/inserted/rejected count deltas, SDK retry/backpressure, task state and poll staleness | Offset movement alone doesn't imply insert success; a dead collector can emit nothing |
| Consumer | Synthetic query visibility and downstream model freshness, completeness/release status, query and warehouse delays | Query timing includes polling/query overhead and may not be the bare commit clock |

For Kafka, use `kafka-consumer-groups.sh --bootstrap-server "$BOOTSTRAP" --group "$GROUP" --describe` with the actual group and existing credentials; lag is an offset distance, not necessarily a record count or duration. Use runtime JMX/Connect task telemetry plus source metrics for continual paging; the CLI is an incident command, not the exporter. For direct SDK export periodic channel samples from the **active client** (do not open the channel in a monitoring process just to read status):

```python
import json


def emit_channel_sample(client, channel_names):
    statuses = client.get_channel_statuses(channel_names)
    if set(statuses) != set(channel_names):
        raise RuntimeError("Missing or unexpected Snowpipe Streaming channel statuses")
    for channel, status in statuses.items():
        print(json.dumps({
            "pipe": status.pipe_name,
            "channel": channel,
            "status": status.status_code,
            "committed_token": status.latest_committed_offset_token,
            "rows_inserted": status.rows_inserted_count,
            "row_errors": status.rows_error_count,
            "created_on": status.created_on.isoformat(),
            "status_updated_at": status.last_refreshed_on.isoformat(),
        }), flush=True)
```

Call once per bounded poll interval, e.g. every 30 s; export failures and sample age separately from engine status. Treat resets/recreated channels as a new series epoch, not negative rejects. Keep event IDs and offset tokens as log fields, not high-cardinality metric labels. Restrict telemetry retention; use `pipe`, dataset and partition labels only within a cardinality budget. Account Usage channel history is for **errors** and can lag; it is not heartbeat or complete success history.

```sql
SELECT CREATED_ON, PIPE_NAME, CHANNEL_NAME, END_OFFSET, ROW_ERROR_COUNT
FROM SNOWFLAKE.ACCOUNT_USAGE.SNOWPIPE_STREAMING_CHANNEL_HISTORY
WHERE CREATED_ON >= DATEADD('hour', -24, CURRENT_TIMESTAMP())
  AND PIPE_DATABASE_NAME = 'STREAM_LAB'
  AND PIPE_SCHEMA_NAME = 'RAW'
ORDER BY CREATED_ON DESC;
```

Measure handoff-to-commit using the raw append-only table. Separately run stable-ID canaries from each source route and record first successful query and downstream availability. Bind the canary age to the probe interval and execution timing; an absent probe is unknown, not zero latency.

```sql
WITH recent AS (
  SELECT INGESTED_AT, METADATA$ROW_LAST_COMMIT_TIME AS committed_at
  FROM STREAM_LAB.RAW.RAW_ORDERS
  WHERE INGESTED_AT >= DATEADD('minute', -30, CURRENT_TIMESTAMP())
), timed AS (
  SELECT DATEDIFF('millisecond', INGESTED_AT, committed_at) AS ms FROM recent
)
SELECT COUNT(*) AS rows_in_sample,
       COUNT_IF(ms IS NULL OR ms < 0) AS invalid_clock_rows,
       PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY IFF(ms >= 0, ms, NULL)) AS p95_ms,
       PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY IFF(ms >= 0, ms, NULL)) AS p99_ms
FROM timed;
```

Do not silently treat an empty sample as passing. This query measures committed rows only and can look healthy while events are missing; always pair it with an expectation and error denominator. For end-to-end delay, prefer canaries with `published_at`, `first_visible_at`, `released_at` observed independently; retain actual event type/source and label producer `event_time` lateness separately.

### 6.2 Example on-call policy

These are starting thresholds, not service promises. Tune against workload and agreed user impact. Let an external watchdog alert when the collectors or Snowflake checks are absent; never depend on the failing component as the sole pager.

| Alert / SLO | Example trigger | Owner / first action |
|---|---|---|
| Source-to-raw canary freshness | p95 ≤ 15 s over 30 min with sufficient samples; any canary absent after 60 s pages on an active route | Ingestion / compare producer acknowledgement, source lag and channel commit |
| Oldest pending age | >120 s for 5 min with active input | Ingestion / find hot partition; compare consumer throughput, backpressure and retry rate |
| Source delivery missing | No independently expected heartbeat for 2 periods, even if lag is zero | Source team / confirm publish and connector subscription separately |
| Any new unreconciled reject in a critical stream | Counter increase, error table evidence or reported converter reject | Data owner / halt publication and locate identities; inspect both DLQ and error table |
| Worker/task unavailable or stale sampler | Non-running tasks >2 min outside deployment, or no new samples >3 intervals | Platform / worker health, credentials, network and monitoring availability |
| Downstream release delay | Approved source window not released within its 5 min budget | Consumer model owner / find last successful refresh and missing required identities |

For example, against metrics mapped from your exporter (these names are **application-defined**, not native Snowflake metrics):

```yaml
groups:
  - name: streaming_orders
    rules:
      - alert: OrdersStreamingRejected
        expr: sum by (route) (increase(streaming_row_errors_total{dataset="orders"}[5m])) > 0
        labels:
          severity: page
        annotations:
          summary: "Orders Streaming reported rejected rows"
      - alert: OrdersStreamingSamplerMissing
        expr: |
          (time() - streaming_sample_timestamp_seconds{route="orders-live"} > 90)
          or absent(streaming_sample_timestamp_seconds{route="orders-live"})
        for: 1m
        labels:
          severity: page
        annotations:
          summary: "Orders Streaming sampler is missing or stale"
```

Export `streaming_row_errors_total` as a counter (track epochs); send route, time range, pipe/table and severity in the incident. Deduplicate pages by route/issue, add escalation and resolved notifications, and keep source positions in logs, not pager payloads.

### 6.3 Failure drills and acceptance signals

Run one injected failure at a time against the sandbox. To demonstrate both reject boundaries without confusing the results, use a fresh lab topic/connector for each drill or restore the failed task and reconcile the earlier error first. The following commands intentionally publish invalid inputs:

```bash
# Converter error: malformed JSON. Run this drill separately from the next one.
printf '%s\n' 'not-json' |
  kafka-console-producer.sh --bootstrap-server "$BOOTSTRAP" --topic stream_lab_orders

# Server error: valid JSON but no data object for a NOT NULL target column.
printf '%s\n' '{"metadata":{"event_id":"evt-missing-data-001","source":"lab"}}' |
  kafka-console-producer.sh --bootstrap-server "$BOOTSTRAP" --topic stream_lab_orders
```

Use the connector status and a bounded DLQ consumer for the first drill; use the §5 error-table query for the second. Headers may reveal source identity; limit payload access and use dedicated lab identities. `--max-messages` limits records read, while `--timeout-ms` bounds an empty wait.

```bash
curl -fsS "$CONNECT/connectors/STREAM_LAB_V4/status" |
  jq '{connector: .connector.state, tasks: [.tasks[] | {id,state}]}'
kafka-console-consumer.sh --bootstrap-server "$BOOTSTRAP" --topic stream_lab_dlq \
  --from-beginning --max-messages 1 --timeout-ms 10000 \
  --property print.headers=true --property print.value=false
```

| Drill in disposable lab | Expected evidence and recovery |
|---|---|
| Submit `not-json` to a source topic | Converter failure and configured DLQ observation; capture Kafka identity; strict task may fail. Repair in a new, explicitly routed flow, not by resending arbitrary records to the live channel |
| Send valid JSON with missing `data` via Kafka | Server-side NOT NULL reject and channel/error-table evidence. In this v4 strict config expect task failure when it detects the increase; don't expect a Kafka DLQ row for that server reject |
| Stop SDK during an unconfirmed window | Reopen the same dedicated channel, reconcile checkpoint and inserted count, resume once. Check exact expected positions, not just row totals |
| Pause the connector, create backlog, resume | Observe growing oldest-pending age, then convergence. Record time to clear backlog while live data continues |
| Remove a lab writer grant or break ingest routing | Task/writer fails and external freshness alarm triggers. Restore access and reconcile outcomes before declaring recovery |
| Stop only the source | No new expected heartbeat; channel can still be healthy and broker lag zero |
| Replay from archive | Frozen manifest matches; invalid rows remain in quarantine; second serial publish inserts zero rows |

## 7. Cost: estimate the full pipeline, then reconcile the bill

High-performance ingestion uses an input-volume rate in credits per decimal GB of **uncompressed ingested data values**. It is not compressed Kafka/storage bytes, target table size, or warehouse time. Snowflake describes the metered amount as data values, not JSON structural keys. Measure with real data and verify against your account's metering; metadata values still add volume. Compression reduces wire/storage use, not the uncompressed metering basis. Classic's compute/connection model differs.

Snowflake's public [product example](https://www.snowflake.com/en/product/features/snowpipe-streaming/) documents **0.0037 credits/GB**. Verify the current [Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf) and account agreement. Use your region/edition, effective date, and negotiated price per credit. `$3/credit` below is a **worked assumption**, not a Snowflake quote. A 30-day month has `2,592,000` seconds.

```text
monthly GB       = mean records/s × mean billable value bytes × 2,592,000 / 1e9
ingest credits   = monthly GB × 0.0037 credits/GB
ingest dollars   = ingest credits × contract dollars/credit
total            = ingest dollars + source/broker + writer/connector + network
                  + raw/archive/DLQ storage + requests + recovery/analytics compute
                  + monitoring + operational support
```

| Scenario | Mean input / design peak | Monthly input | Streaming credits | Streaming only at $3/credit |
|---|---|---:|---:|---:|
| Small steady | 100 rows/s × 500 B; peak 300/s | 129.6 GB | 0.48 | $1.44 |
| Typical | 5,000 rows/s × 800 B; peak 15,000/s | 10,368 GB | 38.36 | $115.08 |
| Busy with catch-up | 20,000 rows/s × 1,200 B; peak 60,000/s before backlog recovery | 62,208 GB | 230.17 | $690.51 |

The peaks are capacity inputs, not assumed 24×7 rates. Bytes include values added by the writer; benchmark the difference between minimized transport metadata and a full connector envelope. If replay sends rows again through Streaming, include that volume; archive `COPY` consumes warehouse and other applicable services instead.

For comparison, hold the typical scenario's `10,368 GB/month`, latency SLO and 7-day broker retention constant. The following **illustrative worksheet** prices no cloud vendor; replace each input with your quote and measured usage:

| Monthly line | Direct SDK (same retained source) | Connector v4 | Connector v4 + 30-day archive |
|---|---:|---:|---:|
| Streaming at equal metered volume | $115.08 | $115.08 | $115.08 |
| Shared broker + live network | $450 | $450 | $450 |
| Writer runtime | $90 | $150 | $150 |
| Raw/DLQ + monitoring + downstream compute | $200 | $200 | $200 |
| Archive storage + archive runtime/requests/network + replay compute | $0 | $0 | $75 + $80 + $25 |
| Illustrative subtotal (before labor) | **$855.08** | **$915.08** | **$1,095.08** |

These are not equivalent beyond the stated 7-day recovery requirement: the archive buys a longer recovery horizon. Add expected on-call and engineering time before choosing; connector can be cheaper overall even if the worker line is higher. Model source/cloud egress per path, retained compressed GB-month, requests per sealed file (avoid per-row objects in production), DLQ/log retention, private connectivity and downstream warehouse hours. Managed connector pricing can have separate runtime/task/throughput dimensions. Run a cost guardrail on ingested usage and alert on replay misrouting.

```sql
SELECT DATE_TRUNC('day', m.START_TIME) AS billed_day,
       p.PIPE_CATALOG, p.PIPE_SCHEMA, p.PIPE_NAME,
       SUM(m.CREDITS_USED) AS credits_used
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY m
JOIN SNOWFLAKE.ACCOUNT_USAGE.PIPES p
  ON m.ENTITY_ID = p.PIPE_ID AND m.NAME = p.PIPE_NAME
WHERE m.SERVICE_TYPE = 'SNOWPIPE_STREAMING'
  AND m.START_TIME >= DATEADD('day', -7, CURRENT_TIMESTAMP())
  AND p.PIPE_CATALOG = 'STREAM_LAB'
GROUP BY 1, 2, 3, 4
ORDER BY 1 DESC, 4;
```

Use the [cost guide's metering join](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-cost) to attribute high-performance charges to pipes; reconcile daily aggregates with billing before making a budget promise. Account Usage is delayed; use application metrics to stop an in-flight load test.

## 8. Capacity and load testing: documented limits vs your maximum

The current [service limitations](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-limitations) list a **20 GB/s uncompressed table aggregate**, **2,000 active Named Channels per pipe by default**, **10 pipes/table** and **50,000 pipes/account**. Named Channel defaults include **20 MB/s uncompressed** and **10 requests/s**; the **4 MB per-request REST wire payload cap** is distinct from SDK append batches and uncompressed bytes. Some defaults can be raised via support; the REST payload cap is not adjustable. These are documented limits, not delivered performance. Older benchmarks and connector releases may quote a lower table figure (for example 10 GB/s); neither figure is an SLO. Network, account/region, payload, transformation, worker sizing and query load are usually binding before a service-wide headline.

### 8.1 Estimate throughput before load testing

```text
peak payload MB/s       = peak source records/s × mean payload bytes / 1e6
recovery target rows/s  = normal live rate + backlog rows / recovery target seconds
active channels needed  >= ceil(required throughput / proven sustainable throughput per channel)
```

Example: 600,000 records waiting, 5,000 records/s live, 2 min catch-up target → need **10,000 rows/s sustained during recovery**. If tests show 3,000 rows/s/channel at target p99 with uniformly distributed data, at least four channels are needed, plus headroom. But if one partition alone receives 5,000 rows/s, adding idle channels won't help it. Change partitioning only with a migration plan for keys, ordering and checkpoints.

### 8.2 Run a repeatable, bounded direct SDK baseline

Use a sandbox and explicit budgets. This generator writes a durable input for the **client**, never stages it in Snowflake. Start small and keep an eye on local disk. Save as `make_load.py`:

```python
import argparse
import json
from pathlib import Path

parser = argparse.ArgumentParser()
parser.add_argument("output", type=Path)
parser.add_argument("--rows", type=int, required=True)
parser.add_argument("--payload-bytes", type=int, required=True)
args = parser.parse_args()
if not 1 <= args.rows <= 1_000_000 or not 1 <= args.payload_bytes <= 16_384:
    parser.error("use 1..1000000 rows and 1..16384 payload bytes")
if args.rows * (args.payload_bytes + 200) > 250_000_000:
    parser.error("reduce rows or payload: maximum estimated scratch input is 250 MB")
with args.output.open("x", encoding="utf-8") as file:
    for i in range(1, args.rows + 1):
        row = {
            "data": {"order_id": f"bench-{i}", "body": "x" * args.payload_bytes},
            "metadata": {"event_id": f"bench-{i}", "source": "load-test"},
        }
        file.write(json.dumps(row, separators=(",", ":")) + "\n")
```

```bash
python make_load.py load_small.ndjson --rows 12000 --payload-bytes 700
python write_orders.py load_small.ndjson --rate 200 --window 2048 \
  --channel BENCH_SMALL_200_V1 --stream bench-small-200-v1 --require-new
python make_load.py load_large.ndjson --rows 12000 --payload-bytes 8000
python write_orders.py load_large.ndjson --rate 200 --window 2048 \
  --channel BENCH_LARGE_200_V1 --stream bench-large-200-v1 --require-new
```

`--rate` is nominal per-process offered rate, not guaranteed pacing: a blocked checkpoint can create catch-up bursts. `--window` intentionally bounds the outstanding records; for large payloads reduce the window and monitor memory. This simple baseline uses compressible synthetic bodies and one channel per process; repeat with representative distributions/entropy under applicable data policies to measure real network/CPU impact. Use **new** channel and stream IDs for new tests; use the **same** IDs/source only for the restart measurement.

```sql
WITH sample AS (
  SELECT METADATA:position::NUMBER AS position_no, INGESTED_AT,
         METADATA$ROW_LAST_COMMIT_TIME AS committed_at
  FROM STREAM_LAB.RAW.SDK_ORDERS
  WHERE METADATA:stream::STRING = 'bench-small-200-v1'
), latency AS (
  SELECT *, DATEDIFF('millisecond', INGESTED_AT, committed_at) AS ms FROM sample
)
SELECT COUNT(*) AS inserted, COUNT(DISTINCT position_no) AS distinct_positions,
       MIN(position_no) AS first_position, MAX(position_no) AS last_position,
       COUNT_IF(ms IS NULL OR ms < 0) AS invalid_latency,
       PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY IFF(ms >= 0, ms, NULL)) AS p95_ms,
       PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY IFF(ms >= 0, ms, NULL)) AS p99_ms
FROM latency;
```

For this example the identity check is exactly `12,000` rows, `12,000` distinct positions, `1..12000`, no null/invalid latency and no rejects. Compute sustained accepted rows/s over a fixed measured interval, including checkpoint time; don't divide by the configured source rate. Report source-to-first-query canary p95/p99 as well as handoff-to-commit.

### 8.3 Measure parallelism, skew and recovery

- **Run steps:** warm up, run each load step long enough for steady state and percentile sample sizes, then drain. Start at a safe rate (the 60 s smoke above is not a capacity claim); e.g. test 10+ min per rate, across small and large payloads. Raise rate gradually and stop on SLO/error, memory, or budget breach. Size the generated input to the measurement duration; document SDK/client version, region, account, pipe, workload and concurrency.
- **Uniform/skew:** create one immutable input per partition. Run independent `write_orders.py` processes with distinct `--channel` and `--stream` values and compare aggregate and per-partition latency. For four equal nominal channels use `--rate 200` in each; for the same total at skewed load use `--rate 680` in one and `--rate 40` in each of the other three. In Kafka repeat with explicit partition routing (§3), not only producer key hashing. Confirm offered and observed rates; allocation commands alone do not prove traffic shape.
- **Recovery:** interrupt one lab process during a window; restart the same stream against the immutable source and check exact positions. In Kafka pause and resume the connector while new input continues. Capture peak pending age and elapsed time to the pre-agreed lag threshold, plus rejects and downstream release delay.
- **Publish the operating envelope:** record p95/p99, sustained rows/s and value MB/s, percentage of correct delivered identities, error rate, CPU/RSS, network, queue age, restart/catch-up time and cost per million valid events. A production ceiling is the highest **sustained** passing step with headroom, not the biggest transient peak.

## 9. Migration and cutover

| Existing deployment | Safe migration pattern | Bad shortcut |
|---|---|---|
| Classic direct SDK | Build/verify high-performance target and pipes; test payload compatibility (notably native object `VARIANT`), freeze classic writers, capture per-channel offsets and errors, use documented Named Channel checkpoint initialization, then resume after confirmed positions | Reuse classic methods or assume opening a new high-performance channel automatically copies older checkpoints |
| Kafka v3/classic | Follow the [connector's version-specific migration path](https://docs.snowflake.com/en/user-guide/kafka-connector/index), preserve connector/channel/target identity where required, validate v4 settings and offset migration in a sandbox, and compare actual topic/partition positions | Copy new-install settings into the migration or run old and new consumers against the same raw route |
| File sink to Streaming | Choose a source-coordinate cutover per partition; stop/fence the old producer path, drain and reconcile approved files through that position, then activate streaming after it. If files do not carry source positions, use isolated targets and reconcile using a vetted event identity contract | Use timestamps alone as the cutover cursor or expect file load history to recognize Kafka offsets |

Before any handoff capture source bounds, last committed and last reconciled positions, rejects, owner and deployment/pipe versions. Canary one route before widening. Define rollback as a **new ownership handoff**: stop the new writer, reconcile its writes up to a recorded boundary, then start the old route at a proven safe position or use an isolated replay. Simply restarting the old deployment can overlap data already accepted by the new one.

## 10. Decision and production checklist

| If the requirement is... | Start with... | Reconsider if... |
|---|---|---|
| Exact scheduled file set, controls and reproducible audit | Batch `COPY INTO` | The business truly needs per-event freshness and can define a durable record contract |
| Continually arriving finalized files, minutes of delay are acceptable | File Snowpipe | File buffering dominates latency or expensive file/notification plumbing has no other purpose |
| Seconds-level raw data and offset-based recovery | High-performance Streaming with Named Channels | Your source cannot replay or you cannot operate stable channel ownership |
| Scale-out streaming where duplicates are allowed and made idempotent downstream | Elastic Channels | Order or offset-based exactly-once recovery is mandatory |
| Kafka sink with supported routing/validation | Connector v4 on high-performance | Required mapping, recovery or control is not supported by the deployment tier |
| Low-latency live path plus long replay horizon | Streaming + object archive | No independent archive SLO/owner or retention value justifies the extra path |

- [ ] One active writer per logical partition; stable identity, fenced ownership and retained source.
- [ ] Explicit source, handoff, commit and release clocks; no pipe compile time used as row commit time.
- [ ] Least-privilege writer, reader and recovery roles; secure key rotation/network; no payloads in operational alerts.
- [ ] Verified mapping and representative compatible/incompatible payloads; rejects are monitored and recoverable.
- [ ] Independent expected delivery/canary and reconciliation before strict downstream release.
- [ ] Successful restart, lost ownership, retained replay, post-retention replay, and rollback drills as applicable.
- [ ] Measured SLO, peak/catch-up capacity, cost guardrail, responsible owner and external watchdog.

## 11. Lab cleanup and validation boundary

Before cleanup, stop any archive process cleanly and delete **only** the lab connector (after saving relevant evidence). Only delete the named Kafka topics if they were created for this disposable exercise and contain no other team's data.

```bash
curl -fsS -X DELETE "$CONNECT/connectors/STREAM_LAB_V4" -o /dev/null
```

In the dedicated lab database revoke writer access or drop the dedicated users/roles. Drop `STREAM_LAB` only if you created it solely for this exercise, after confirming all its data can be removed. Remove any lab-specific storage integration separately, retire the two lab keys, and apply the bucket's approved cleanup/retention policy to the exact sandbox prefix, not its parent. Do not copy these cleanup actions into shared environments.

```sql
DROP USER IF EXISTS STREAM_LAB_KAFKA;
DROP USER IF EXISTS STREAM_LAB_SDK;
DROP DATABASE IF EXISTS STREAM_LAB;  -- Disposable lab database only.
DROP ROLE IF EXISTS STREAM_LAB_KAFKA_WRITER;
DROP ROLE IF EXISTS STREAM_LAB_WRITER;
```

**Validation boundary:** the guide's SDK surface can be inspected with the pinned package without an account. Run the exact two-row restart test, the custom/Elastic writes, Kafka routing plus both reject paths, and archive double-`MERGE` acceptance in a non-production account before rollout. The SQL, connector, alerts and AWS recovery examples have not been executed against live services for this guide; capacity figures and bill examples are documented limits or calculations, not measured throughput or live usage.

## References

- Snowflake: [Streaming overview](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/data-load-snowpipe-streaming-overview), [PIPE object](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-pipe-object), [Named Channels and recovery](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-channels), [access control](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-access-control), [network access](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-network-connectivity).
- SDK: [Named tutorial](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-getting-started), [Elastic tutorial](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-elastic-channels-getting-started), [Python SDK API](https://docs.snowflake.com/en/user-guide/snowpipe-streaming-sdk-python/reference/latest/api/snowflake/ingest/streaming/index), [SDK release package](https://pypi.org/project/snowpipe-streaming/1.10.0/), [classic migration](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-migration).
- Kafka: [v4 overview and Confluent support](https://docs.snowflake.com/en/user-guide/kafka-connector/index), [install/config](https://docs.snowflake.com/en/user-guide/kafka-connector/setup-kafka), [Snowflake grants](https://docs.snowflake.com/en/user-guide/kafka-connector/setup-snowflake), [routing and metadata](https://docs.snowflake.com/en/user-guide/kafka-connector/how-the-connector-works), [error modes](https://docs.snowflake.com/en/user-guide/kafka-connector/validation-error-handling), [v4 release notes](https://docs.snowflake.com/en/release-notes/clients-drivers/kafka-connector-2026).
- Operations: [server error tables](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-error-tables), [channel history](https://docs.snowflake.com/en/sql-reference/account-usage/snowpipe_streaming_channel_history), [row timestamps](https://docs.snowflake.com/en/user-guide/data-engineering/row-timestamps), [limits](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-limitations), [metering](https://docs.snowflake.com/en/user-guide/snowpipe-streaming/snowpipe-streaming-high-performance-cost).
