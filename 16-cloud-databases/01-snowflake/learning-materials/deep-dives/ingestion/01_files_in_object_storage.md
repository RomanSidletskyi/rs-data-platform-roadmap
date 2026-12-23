# Files in Object Storage: Publish, Verify, and Operate

## 1. Purpose and boundaries

This guide explains the path **from a data source to a complete, readable set of files in object storage**, ready for a Snowflake ingestion mechanism to consume.

It covers Amazon S3, Google Cloud Storage (GCS), and Azure Blob Storage. The storage concepts are shared, but IAM, conditional writes, monitoring, and command-line tools differ by provider. Provider-specific examples are identified as such; illustrative values are not production settings.

Start here if you know what a file and an API are but have not built a landing zone. For an architecture review, start with the [delivery protocol](#6-publish-complete-replayable-deliveries), then use the [decision checklist](#13-architecture-decision-checklist). The worked `orders` delivery ties the concepts to three files and 30 records.

The guide does not configure a Snowflake stage, `COPY INTO`, Snowpipe, or a Snowpipe Streaming client. Continue to the [base ingestion guide](../Snowflake_ingestion.md) for the overview and to the later ingestion guides for those Snowflake-side steps.

To reproduce the storage path on Azure with a deterministic three-file batch, follow the [Azure Blob delivery hands-on](03_hands_on_azure_blob_delivery.md).

After reading, you should be able to:

- explain the difference between a source, a producer, a storage object, and a consumer;
- choose a file layout, format, compression, and file-rotation policy from requirements;
- explain when one object is ready and when a multi-object batch is complete;
- assign separate cloud, Snowflake, and Airflow permissions;
- plan safe retries, corrections, retention, monitoring, and debugging;
- compare Kafka, database CDC, and REST extraction without assuming they have identical delivery guarantees.

### End-to-end mental model

```mermaid
flowchart LR
    SRC[Kafka, database, or REST API] --> P[Producer, connector, or extractor]
    P -->|write data objects| OBJ[(S3, GCS, or Azure Blob)]
    P -->|publish completion record last for a batch| MAN[Batch manifest]
    OBJ --> V[Independent verifier]
    MAN --> V
    V -->|complete and readable| READY[Ready for Snowflake ingestion]
    READY --> STAGE[Stage and storage integration]
    STAGE --> LOAD[Batch COPY INTO or Snowpipe]
```

The producer creates objects. For a multi-file batch, a manifest identifies what was published. A **source checkpoint** is a separate record of where the extractor or connector can safely resume. A verifier checks the stored delivery using a reader identity. This diagram shows a verify-before-load path; Snowpipe auto-ingest can instead load files independently and gate downstream publication after reconciliation.

> **Trap:** “I can see a file in the bucket, so the batch is ready.”
>
> **Why this is insufficient:** a producer may still be writing other objects, may have crashed after uploading only part of a batch, or may have published a completion marker too early. Object existence proves only that an object is visible; it does not prove that a business delivery is complete.

## 2. The storage vocabulary

Consider this example:

```text
bucket/container: company-data
object key:       landing/orders/arrival_date=2026-12-22/batch_id=orders-0042/part-0001.jsonl.gz
```

| Term | Meaning | Example |
| --- | --- | --- |
| Bucket / container | A provider-managed namespace for objects. Azure Blob Storage uses a storage account and container; S3 and GCS use buckets. | `company-data` |
| Object | A stored byte sequence plus metadata and provider-managed identity/version information. | The compressed JSON Lines file |
| Object key / name | The name used to address an object. Slash-separated components usually look like folders, but object storage is not necessarily a filesystem. | `landing/orders/.../part-0001.jsonl.gz` |
| Prefix | A string prefix used to group or select keys. It can be used for access and lifecycle rules, subject to provider-specific IAM semantics. | `landing/orders/` |
| Generation / version / ETag | Provider-specific object state used for versioning, conditional operations, or diagnostics. These values do not have identical semantics across providers. | A GCS generation or S3 version ID |

Do not assume that an ETag is a portable content checksum. Multipart uploads and provider-specific behavior can make that assumption false. If content integrity matters, define a checksum algorithm in the data contract and record the calculated digest in the manifest.

Think in operations: **list** discovers names, **HEAD/stat** inspects metadata, and **GET** reads the actual bytes. If a reader can list `part-0001.jsonl.gz`, that does not prove it can download or decrypt it. If the object's size is correct, that does not prove the bytes match. Likewise, a successful multipart upload part is not a readable object: the top-level upload must be finalized (for example, S3 completes the multipart upload, or Azure commits the block list). Even then, storage has not parsed the file or checked the other files in the batch.

A provider/SDK checksum can validate an upload in transit when configured and supported. A contract digest lets the downstream reader compare the bytes it actually fetched with the bytes the publisher declared. Use the same byte representation on both sides: checksumming decompressed data on one side and compressed data on the other will never agree, even for an intact object.

### Event time and arrival time

Use names that make the time meaning explicit:

- **Event time:** when the source says the business event happened.
- **Source update time:** when a source row or record changed.
- **Arrival time:** when the producer received or exported the data.
- **Publication time:** when the object or batch became available in storage.
- **Ingestion time:** when a downstream consumer loaded the data.

Partitioning only by event date can cause a late event to rewrite or revisit an old prefix. Partitioning only by arrival date can make event-time analysis less direct. Choose based on downstream reads and late-arrival handling; record the other relevant timestamps in the payload or manifest.

## 3. Who writes the files?

A source system does not necessarily write files itself. A producer component reads or receives source data, tracks progress, serializes records, and writes objects.

```mermaid
flowchart TD
    K[Kafka topic] --> KS[Kafka Connect sink]
    PG[PostgreSQL tables and WAL] --> CDC[CDC connector]
    CDC --> KT[Kafka topics]
    KT --> KS
    API[Partner REST API] --> EX[Scheduled extractor]
    KS --> STORE[(Object storage)]
    EX --> STORE
    STORE --> VER[Verifier]
    VER --> READY[Complete delivery]
```

| Source | File publisher | Progress to preserve | Suitable when | Main caveat |
| --- | --- | --- | --- | --- |
| Kafka | Kafka Connect object-storage sink or a maintained consumer/writer | Topic, partition, offsets, connector state | Events already flow through Kafka and files are a useful replay/consumer boundary | File commit, connector offset, and business-event deduplication are distinct concerns |
| Relational database | Log-based CDC connector, managed CDC service, or a deliberate batch extractor | Source log position (for example, WAL/LSN), snapshot state, table/key | Inserts, updates, and deletes must be captured with source ordering | Replication slots/log retention and initial snapshots need operational ownership |
| REST API | Scheduled extractor, managed transfer service, or event receiver | Cursor, page token, watermark, or delivery ID | The API exposes history or incremental reads and a bounded extraction can complete | Pagination, rate limits, late changes, and API retention constrain completeness |

Choose the **delivery unit** before choosing the tool. A Kafka consumer can usually use each finalized file independently if consumers do not need an atomic cross-partition window. A database bootstrap may instead require a consistent snapshot of several tables, with a recorded boundary before streaming changes. A partner API export often has a finite window, and the delivery is incomplete until all pages for that window have been published. The publisher owns this boundary; the scheduler cannot infer it from a successful task run or an object listing. The [production cases](#9-production-case-studies) show how these choices change recovery.

### Where orchestration fits

Airflow is useful for bounded work with a start, end, retries, and an operational run record: for example, “extract the partner API window, write files, publish a manifest, verify the batch.” It can also schedule a Snowflake load in a later step.

Airflow is not automatically the right process for a continuously running Kafka consumer. Prefer a connector/runtime designed to continuously consume, manage offsets, and recover. Airflow can deploy, monitor, or coordinate that runtime without replacing its streaming semantics.

## 4. Decide the storage layout

### 4.1 Separate buckets or prefixes?

| Design | Pros | Cons | Prefer it when |
| --- | --- | --- | --- |
| Separate bucket/container | Stronger policy, lifecycle, ownership, and blast-radius boundary; easier to reason about distinct retention requirements | More resources and policies to provision; cross-bucket operations and inventory are more involved | Domains have different sensitivity, owners, regions, retention, or independent lifecycle |
| Shared bucket/container with prefixes | Fewer resources; simple centralized provisioning; convenient for one platform team | Prefix policies and lifecycle can be harder to review; a broad grant can expose multiple feeds | Feeds share an owner, region, security classification, and operational policy |

An illustrative layout:

```text
landing/<source>/<entity>/arrival_date=YYYY-MM-DD/batch_id=<id>/data/data-0001.jsonl.gz
control/<source>/<entity>/arrival_date=YYYY-MM-DD/batch_id=<id>/_manifest.json
```

Use deterministic, validated key components. Do not put credentials, personal data, or untrusted source text in object names. Decide whether identifiers are case-sensitive and whether corrections create a new `batch_id` or a new explicit revision.

In this layout the `control/` prefix is not an ingestion target. Object notifications and Snowflake discovery should select the data location, not the manifest, quarantine objects, or temporary output. Section 8 uses a single batch prefix for a storage-only exercise; before attaching Snowpipe, split the controls out or prove that the configured event/discovery filters exclude them.

**Bad approach:** grant the writer and reader access to the entire shared landing bucket because they both handle `orders`. One policy mistake then affects every feed in that bucket. **Good approach:** share only if the feeds need the same regional, lifecycle, and security settings; grant access at supported feed boundaries. Use a separate bucket/container when required policies diverge or when the provider cannot enforce the requested boundary with prefixes alone.

**Verification:** using test identities, write and read `orders`, then attempt the same actions for a disposable sibling feed. Confirm the lifecycle policy applies to the intended objects only. A successful upload in the right prefix is necessary, but it does not test isolation.

### 4.2 Event date versus arrival date

**Late arrival** means a record first reaches the landing zone after its business event time. A **late correction** changes a previously delivered record. Keep both `event_time` and arrival/publication time; they answer different questions.

**Bad approach:** use only `event_date` in the storage key and assume that a producer will never receive late or corrected events.

```text
landing/orders/event_date=2026-12-01/part-0001.parquet
```

**Why bad:** a late correction can target an already published prefix. Depending on the writer and key naming, it can overwrite an object, create an ambiguous second object, or be missed by a consumer that scanned the prefix earlier.

**Better approach:** for a general landing zone, use immutable delivery keys organized by `arrival_date` and `batch_id`, and preserve event time and source version/order in the records. Derive business-date groupings downstream. If event-date paths are required, define how consumers discover corrections in old prefixes and how affected dates are replayed.

For example, order `O-17` happened on December 1, but its first version arrived on December 3. Store that version under `arrival_date=2026-12-03`; its business date is still December 1. If a second source version corrects its amount on December 22, store it under a new delivery key for December 22. Downstream compares source versions, updates the current state, and recomputes December 1. If the correction also changes the business date to December 2, recompute **both** dates. Replaying version 1 later must not replace version 2 merely because it was ingested last.

An event delayed within a valid delivery and an **entire expected delivery** that misses its deadline are different failures. In the first case, accept the event and mark the affected period for recomputation under the feed's policy. In the second, alert on the missing batch, keep the affected result provisional if the business requires complete input, and verify/reconcile when the batch arrives. Do not create a fake empty manifest to clear the alert.

**Trade-off:** arrival-based layout makes new deliveries and replay easier to find but requires downstream event-time processing. Event-time layout helps business-date-oriented reads but requires an explicit correction protocol and historical-prefix discovery.

**Verification:** publish one on-time and one late event; prove that both remain addressable and that the consumer can identify their event and arrival times.

For the full cross-layer treatment—including Snowflake file-load behavior, raw history, dbt current state, affected-date recomputation, lateness policies, and replay—see [Late data, corrections, and replay](02_late_data_corrections_and_replay.md).

## 5. Choose format, compression, and object size

### 5.1 Format options

| Format | Good fit | Advantages | Costs / risks |
| --- | --- | --- | --- |
| CSV | Simple, flat, partner-controlled exports | Human-readable; widely supported | Delimiter, quoting, escaping, header, encoding, and type ambiguity; schema changes can be hard to detect |
| JSON Lines (one JSON document per line) | Events, nested payloads, evolving source fields | Natural event boundary; flexible payload | Larger and more expensive to scan than a compact columnar representation in many workloads; schema quality still needs validation |
| Parquet | Typed analytical batches and column-oriented consumption | Columnar encoding, compression, typed fields, selective reads | Producer needs a compatible writer/schema strategy; schema evolution and nested types need deliberate handling |

Choose based on producer capability, downstream format support, schema contract, expected query shape, and operational skill. A flexible format does not remove the need to validate required fields, types, and semantic changes.

**Example:** a partner sends order ID `0012`, a decimal amount, an optional comment containing a comma, and a timestamp. CSV can work if the contract specifies that IDs are strings, how quotes and newlines are escaped, whether blank means null, and how timestamps and decimal amounts are represented. JSON Lines keeps the same fields together and can include a nested address, but still needs rules for missing vs explicit `null`, timestamp offsets, and decimal precision. Parquet can store decimals and typed columns directly; specify precision/scale, timestamp type and timezone interpretation, and how old and new schemas will be read together. For a bounded feed, test the same valid, null, malformed, and older-schema samples in both the writer and the intended reader before switching formats. A smaller output is not an improvement if it changes values.

### 5.2 Compression

Compression reduces bytes stored and transferred, but costs CPU and can affect downstream processing. Use a codec supported by the producer and every intended reader. Record the actual format and codec in the manifest or feed contract; do not infer it only from a filename suffix.

| Option | Choose it when | What to verify |
| --- | --- | --- |
| Uncompressed CSV/JSON Lines | A small, infrequent export values simplicity or compression CPU is a bottleneck | More bytes on disk/network are acceptable; parsing, visibility time, and end-to-end load agree with the baseline |
| Gzip for CSV/JSON Lines | Writer and reader support it and reduced transfer/storage matters | Measure compression CPU and file-level parallelism; read through to the end of the stream and reject unreadable/corrupt output |
| A codec inside Parquet (for example, Snappy) | You control the analytical file writer and readers | Query the same typed columns; test compatibility and whether compression, read time, or writer CPU is the actual constraint |

Use the same records for comparisons. Record the ratio of uncompressed to stored bytes, writer CPU/time, object visibility latency, and reader load time. Do not gzip a Parquet file simply because gzip helped a text export; an external wrapper can interfere with readers that need direct access to Parquet's internal structures.

### 5.3 File size and rotation

The file-size choice balances parallelism, request/metadata overhead, latency, retry scope, and consumer behavior:

- **Very small files:** low time-to-visibility but more objects and per-object overhead, and potentially poor downstream load efficiency.
- **Larger files:** fewer objects and often more efficient bulk loading, but longer buffering delay and a larger unit to retry.
- **One enormous file:** limits parallel loading and makes a retry expensive; avoid treating a single huge export as automatically optimal.

Snowflake's [data-file preparation guidance](https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare) recommends starting around **100–250 MB compressed (or larger)** for efficient parallel load operations, not a minimum file size or a universal target for Snowpipe. Measure with the chosen format, cloud, workload, freshness requirement, and load path.

Common rotation controls:

| Rotate when… | Benefits | Trade-offs | Typical fit |
| --- | --- | --- | --- |
| Record count reaches a limit | Predictable record count per object | Record sizes vary; byte size can vary substantially | Stable, similarly sized events |
| Compressed/uncompressed byte threshold is reached | Direct control of object size | Requires accounting for serialization/compression and possibly buffering | Bulk analytical files |
| A wall-clock timer closes a non-empty buffer | Bounds time spent waiting for rotation even if no more events arrive | Sparse intervals can create small files; check how the connector schedules flushes | Low-volume continuous streams |
| First of size or wall-clock thresholds is reached | Limits buffering on both high- and low-volume paths | More configuration; flush/upload/notification time still adds latency | General continuous file delivery |

**Worked estimate (illustrative):** one busy writer seeing 2,000 records/s at an observed 200 compressed bytes/record buffers about 24 MB in 60 seconds; at that rate it needs about 250 seconds to reach 100 MB. If the end-to-end freshness budget is 90 seconds, a size-only 100 MB target already fails before you count upload and loading. Budget time for those steps, then test a lower size or timer threshold. Estimate per writer or partition, not just for the topic as a whole; slow partitions take longer. For Kafka connector-specific trigger semantics and restart tests, see [Case 1](#case-1-kafka-telemetry-creates-excessive-small-files).

## 6. Publish complete, replayable deliveries

### 6.1 A simple delivery contract

Suppose the `orders` API exposes a repeatable export for a fixed source window, and its contract or a separate source control record says that export contains **30 records**. The extractor writes three gzip files of ten orders each. The **manifest** declares which exact files constitute this delivery; it is a commit marker for readers that honor it, not a storage transaction spanning three objects. Section 8 generates a matching storage fixture with real byte counts and digests.

| Contract field | What it answers | What the consumer should do |
| --- | --- | --- |
| `contract_version`, `feed`, `batch_id` | Which protocol and expected delivery is this? | Validate the version and match the expected feed/batch. Reject unknown versions rather than guessing how to parse them. |
| Source window, snapshot/export ID, or offset ranges | Which part of the source does the delivery claim to represent? | Check the scope against the schedule or source control record when available. Specify inclusive/exclusive boundaries. A cursor used to fetch the next page is not necessarily a durable progress checkpoint. |
| `files[].key`, optional object version/generation | Which object is intended, and which version if the key can change? | Read only declared objects under the authorized location. Define whether keys are relative or full names; reject duplicates and names outside the delivery scope. Use immutable keys or actually pin reads to the recorded versions where supported. |
| `files[].bytes` and `files[].sha256` | How many stored bytes and which exact byte sequence should be present? | For this example, check size and SHA-256 on the **compressed** bytes, before decompressing. The size is a quick check, not a substitute for the digest. A digest from an untrusted or rewritten manifest is not proof of authenticity; restrict who can publish the manifest. |
| `files[].records` and `total_records` | How many records should parse per file and in the whole delivery? | Compare per-file counts, their sum, and any independently expected total. Thirty records can still contain a duplicate and omit an order, so reconcile identities where required. |
| Format/codec, schema version, and any revision/supersedes fields | How should the files be interpreted, and does this delivery replace an earlier one? | Use the versioned feed contract or the manifest, not just the suffix. Do not treat a correction as an ordinary retry. |

`status: complete` is the **producer's assertion**. `VERIFIED` is an independent reader's result. An explicit empty manifest can be valid if the API confirms the whole window and the contract permits zero rows. No manifest at the deadline is an unknown/missing delivery, not an empty one.

### 6.2 Retries, corrections, and replay

| Operation | Identity | Expected behavior |
| --- | --- | --- |
| Retry after a transient fault or crash | Same logical `batch_id`; log a new `attempt_id` | Reuse the same object keys only when the recipe is repeatable and the bytes match. A restart is not a new business delivery. |
| Correction to already published data | New immutable objects and an explicit revision or supersedes link | Preserve the earlier delivery; let downstream apply source ordering and recompute affected results. |
| Replay of a known delivery | Same versioned input; new replay request/run and explicit target | Read the known bytes again. Reconcile or deduplicate by the feed's business key and source version, not just the filename. |

If pagination is not repeatable (for example, mutable page-number results), restarting at page two can mix two different snapshots. Use a stable export ID if the API provides one. Otherwise, write each attempt to its own prefix, publish a manifest selecting **one** accepted attempt for the logical batch, and be explicit about what the API can and cannot prove. Attempt isolation prevents mixing pages; it does not turn a mutable API into a consistent snapshot.

Provider-specific conditional write mechanisms are not interchangeable:

| Provider | Example create-only guard | Important note |
| --- | --- | --- |
| Amazon S3 | `If-None-Match: *` on supported write operations | A conflicting existing current object causes a precondition failure; verify API/operation support and IAM permissions |
| Google Cloud Storage | `ifGenerationMatch=0` | The write succeeds only if no live object exists at that name |
| Azure Blob Storage | `If-None-Match: *` | Conditional headers are evaluated by Blob service operations; handle precondition failures explicitly |

Consult the provider references in [Further reading](#15-further-reading) for operation-specific behavior. Do not use `overwrite=false` in application code as a substitute for a server-side conditional request if concurrent writers can use the same key.

Create-only protects a particular write, not the entire retention period. If someone deletes the live object, some create-only predicates can succeed on the same name again. Enforce the no-overwrite/no-delete policy for normal runtime identities and retain exact versions when the design requires them.

### 6.3 Publication order: what each step proves

```mermaid
sequenceDiagram
    participant P as Producer
    participant S as Object storage
    participant V as Independent verifier
    participant C as Source checkpoint
    P->>S: Finalize the three data objects
    S-->>P: Confirm object writes
    Note over P: Confirm the source scope and all writes
    P->>S: Publish the manifest last
    V->>S: Read manifest and exact declared objects
    V-->>P: Record VERIFIED or failure
    Note over P,C: In this design, commit only after VERIFIED
    P->>C: Advance the expected previous position
```

| Step | Owner and action in `orders-0042` | Proof to retain | Stop or recover if it fails |
| --- | --- | --- | --- |
| 1. Fix the scope and keys | Extractor binds the logical batch to one source window/export and chooses `data-0001` through `data-0003`. | Expected window, source export identity if available, `batch_id`, and planned keys for the fixed fixture. | A retry must reuse the same logical scope. Do not resume a stale page token from a different export. |
| 2. Finalize each write | Writer uploads each file and waits for the storage service's final result. For staged/multipart uploads, part-level success is insufficient. | Exact object key, storage request/result, and version/generation if needed. | On an ambiguous timeout, inspect the intended object; the acknowledgement may be lost even if the bytes were written. |
| 3. Record the file metadata | Writer records the bytes and digest for the encoded file it sent, plus the number of serialized orders. | Three per-file entries with exact names, local byte counts, digests, and ten records each. | A mismatching existing object blocks the delivery. Lowering the expected count or copying the conflicting remote digest into the manifest would hide the error. |
| 4. Validate extraction and uploads | Publisher confirms it reached the API's terminal page for the requested export, reconciles the source total if supplied, and checks that all required writes completed. | API export/snapshot and terminal-page evidence, source total or other agreed control, and three confirmed object outcomes. | If page two or file three failed, leave the batch unpublished. A manifest built from whichever uploads happened to succeed can describe an incomplete export perfectly. |
| 5. Publish the manifest last | Publisher conditionally creates the manifest listing exactly the accepted files. An independent verifier then checks it and reads those objects. | A readable manifest, its identity, and a separate verifier outcome with per-file observations. | If the manifest write's response is lost, read it back and compare the logical delivery, source scope, and exact file set/metadata. Do not create a second release for the same batch. |
| 6. Commit source progress | Source progress owner advances the cursor only after its contract's durable-delivery condition. In this example, wait for the manifest and reader verification. | Previous and new checkpoint plus the accepted `batch_id` or other durable delivery reference. | On crash after publication but before commit, reconcile the published batch and resume the checkpoint transition without publishing different bytes. Guard against overlapping runs or advancing past an unresolved earlier window. |

**Bad approach:** poll the prefix and publish as soon as the first object appears, then advance the checkpoint based on the latest page fetched. A crash can leave `data-0001` readable and the other 20 orders permanently skipped. **Good approach:** separate object, delivery, and checkpoint state; schedule readers against the verified manifest and load only its files. **Trade-off:** the stronger contract delays consumers until the last object and the verification step, and adds metadata and reads. It is worth it if the consumer must never publish an incomplete window.

Some protocols commit after a durable sink write without waiting for a separate verification job. That can work if repair is possible from retained immutable data and there is a durable record of what to verify/replay. Do not require Snowflake to finish before advancing a source checkpoint unless the source-to-destination protocol actually promises that. For independently consumable Kafka output, the sink can checkpoint after committing the relevant file/range; a manifest is unnecessary unless consumers need a stronger batch boundary.

**Verification:** stop a test writer after two uploads, after the manifest write, and after the checkpoint update. In the first run no complete delivery is visible; in the second a retry recovers the checkpoint without publishing another manifest; in the third the next run starts at the next permitted source position. Keep the same source export and compare file names, digests, and source progress across runs.

### 6.4 Who knows the file was delivered without errors?

**The producer knows that storage confirmed the write. The verifier knows that the stored file is readable and matches the delivery contract. Snowflake knows which files and rows it loaded or rejected. Downstream checks, such as dbt tests and source reconciliation, tell you whether the data is fit to publish.** Keep these outcomes separate in the run record.

**`VERIFIED` is a status your pipeline defines, not a built-in status in object storage or Snowpipe.** The pipeline team must implement the check or configure a tool that enforces the same contract. For example, an Airflow task using a dedicated read-only cloud identity can read the manifest, check it against the expected delivery, fetch each listed object, and compare its stored byte count and checksum. It records the result in a delivery ledger (for example, `OPS.DELIVERY_STATUS`), keyed by feed and batch ID, with the manifest identity and observed counts. This check can run automatically once configured; merely uploading a manifest does not run it. See [the executable verifier example](#84-independent-verifier).

For `orders-0042`, two files with matching checksums do not prove a complete delivery if the independent source record expects 30 orders and those files contain only 20. Without an independent expectation, the verifier can prove that the declared files match the manifest, not that the producer extracted everything. For a bounded Kafka delivery, the contract can instead specify expected offset ranges per partition and how to reconcile the records in those ranges.

| Layer | What proves success | What it does not prove |
| --- | --- | --- |
| Storage service and producer | Successful final object write, or reconciliation by reading back the exact bytes/metadata after an uncertain result | All intended files were written, or the producer extracted all data from the source |
| Independent verifier with reader permissions | Expected manifest, exact files, successful reads, matching stored byte counts/checksums, and any agreed format/record checks | The producer extracted the full source scope; that needs separate evidence such as the terminal page, a source-provided total, or the agreed offset ranges |
| Snowflake loader | Bulk `COPY INTO` result/query status or pipe load history with per-file outcomes and loaded/error counts | The batch is complete unless compared with the manifest, or the records follow business rules |
| Downstream quality and publication job | Reconciliation against expected counts/identities and contract tests such as unique order keys, permitted amounts, and source versions | That the next expected delivery will arrive; check that with an independent schedule |

**A checksum answers “are these the same bytes?”, not “are these valid data?”** A producer can calculate the correct checksum for a file containing malformed JSON; a byte-only verifier will accept those bytes, but a verifier that parses JSON Lines will reject them. An intact, syntactically valid JSON file can also fail a Snowflake type conversion. Finally, a typed amount can load correctly but still violate a business rule.

#### How does a consumer know a file has finished writing?

With finalized objects under new keys, the consumer reads the completed object, not the in-progress upload. S3 makes the object readable by its final key after [multipart completion](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html), and GCS exposes the object after a [resumable upload completes](https://cloud.google.com/storage/docs/resumable-uploads). For ADLS Gen2 writers that use `CreateFile` and then append data, [filter Azure events for `FlushWithClose`](https://learn.microsoft.com/en-us/azure/event-grid/event-schema-blob-storage) when the notification must mean the file was fully committed.

In `Kafka sink → object storage → Snowpipe auto-ingest`, [the storage event](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto) tells Snowpipe that **one object** is available. If two ten-record files finish while the third is still being written, Snowpipe can load 20 rows into raw; it does not wait for the manifest or for `VERIFIED`. A finalized file can also be logically short: if the writer closes it after five of ten intended records, storage can still publish it successfully. Detect that by reconciling against the delivery contract, not by checking whether the upload finished.

If raw must not receive an incomplete batch through this path, use **verifier → batch `COPY INTO` of the exact verified file set**, without auto-ingest on that path. If raw may receive partial data, keep auto-ingest and gate downstream publication on **both** `VERIFIED` and reconciled Snowflake load results. Neither status substitutes for the other.

### 6.5 Failure handling: pause the right layer

#### 1. The third object fails to upload or the request times out

The producer does **not** publish the manifest or advance the checkpoint. A timeout does not say whether storage rejected the write or stored the bytes and lost the acknowledgement. Before retrying, reconcile the intended key using an authorized identity or a narrowly scoped reconciliation worker:

- **Confirmed absent:** retry the same write with a server-side create-only guard. Use bounded attempts and backoff for transient errors; alert when the budget is exhausted.
- **Present and matches the intended bytes/identity:** treat the write as complete and continue without uploading it again.
- **Present with different bytes:** stop and report a delivery conflict. Never replace the object just to make the retry succeed.
- **Cannot determine presence or contents:** keep the outcome unknown. A `403` is not proof of absence. Fix the read path or escalate instead of advancing the checkpoint.

The producer operator closes the incident when all three final objects match their intended identities and publication can proceed.

#### 2. A manifest exists, but the verifier cannot confirm a file

If `data-0003.jsonl.gz` is missing, denied, or has different bytes, the batch does **not** reach `VERIFIED`. Record the batch ID, object key, reader identity, and specific reason. Retry transient storage failures within budget. Investigate permission failures using the real reader path. For a content mismatch, keep the original bytes and manifest and quarantine the delivery logically (mark it ineligible for consumption); do not delete evidence or change the manifest to match whatever bytes are present.

For a missing object, restore the exact expected bytes only if the recovery contract allows it. If the contents need to change, publish a new, explicit correction. Re-run the verifier as the reader and prove three matching files and 30 observed records before releasing a strict batch.

#### 3. All files are delivered, but Snowflake rejects one record

Take three files of ten records. Suppose one record has a valid JSON field such as `"amount": "unknown"` and the configured load reports it as a row-level numeric conversion error. A verifier that checks JSON syntax but not the target type accepts the storage delivery; Snowflake rejects the record. Malformed JSON is another example **if the upstream verifier only checks bytes and the loader can isolate the single bad record**. The account-free verifier in Section 8 parses JSON, so it blocks malformed JSON before a verify-first load. The counts below are for a supported row-level load error, not for an unreadable file or a separate failed SQL transformation.

| [Snowflake `ON_ERROR` option](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table) | Outcome for these 30 records | When to use it |
| --- | --- | --- |
| `ABORT_STATEMENT` (bulk `COPY INTO` default) | A single `COPY INTO` of the three files aborts; no rows from **that statement** are committed. Earlier successful statements are unaffected. | A bounded, strict delivery that can load all required files in one statement. Use the statement error/query status to diagnose an aborted load. |
| `SKIP_FILE` (Snowpipe default) | The offending file is skipped; the other two can contribute 20 rows. | Files are independent for raw ingestion, or a downstream gate prevents partial business publication. |
| `CONTINUE` | 29 valid records can land and one is rejected. This assumes a row-level error, not a file that cannot be read. | Partial raw acceptance is an explicit requirement, with rejected-row handling, reconciliation, and a recovery path. |

For a strict bounded load, the orchestrator can validate the manifest first and pass an explicit file set to `COPY INTO`. **Snowpipe auto-ingest does not wait for a custom manifest.** If it ingests incrementally, keep the raw history but gate the mart on verification, reconciled file/row results, and quality checks. With `CONTINUE`, [Snowpipe error notifications](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-errors) do not cover a file that only partially loads. Inspect `COPY_HISTORY` and any configured error logging; no alert alone does not mean success.

If 29 rows are already in raw, do not delete them or run `FORCE` on the same input without a plan. The loader owner records the file, query ID or pipe, and accepted/rejected counts, then chooses a controlled correction or an isolated replay. Reconcile against the accepted delivery and deduplicate by the agreed identity before releasing it downstream.

#### 4. All 30 rows load, but quality checks fail

For example, two rows contain the same order ID and one expected order is missing. Both storage verification and a 30-row load count can still pass. Hold publication, identify the business rule or missing identity, and fix the source or its mapping. The quality owner proves the corrected batch against the applicable keys, amounts, and source versions, not just the same row count.

```text
orders-0042: 3/3 expected objects verified
          -> 30/30 expected rows reconciled, no unresolved rejects
          -> business checks pass
          -> downstream publication allowed
```

**Architecture insight:** each layer proves a different fact. A batch that tolerates partial raw ingestion still needs its own publication rule; a retry at the wrong layer can duplicate data without fixing the original failure. See [loading patterns](../03_data_loading_patterns.md) for Snowflake-side controls and [late data and replay](02_late_data_corrections_and_replay.md) for correction semantics.

### 6.6 Worked decision: replacing a finance provider's `latest.csv`

Finance needs to replay the exact daily settlement after a downstream incident. The provider can also send a correction later.

**Trap:** durable object storage does not make a mutable key a durable identity for one delivery.

**Bad approach:** publish a daily settlement to a mutable key, then use that same key as the replay input:

```python
upload_file("settlement.csv", "landing/finance/latest.csv", overwrite=True)
```

If a later delivery replaces `latest.csv`, replay reads different bytes. Versioning can retain old bytes, but a replay still needs the exact version ID; “read latest” is not a version-pinned read.

**Good approach:** use one immutable key per release. Publish the exact file list in a separate control manifest. A correction uses its own key and links back to the original:

```text
landing/finance/settlement/batch_id=settlement-2026-12-22-r01/data.csv
control/finance/settlement/batch_id=settlement-2026-12-22-r01/_manifest.json
landing/finance/settlement/batch_id=settlement-2026-12-22-r02/data.csv
control/finance/settlement/batch_id=settlement-2026-12-22-r02/_manifest.json
```

```json
{
  "feed": "finance_settlement",
  "batch_id": "settlement-2026-12-22-r02",
  "revision": 2,
  "supersedes": "settlement-2026-12-22-r01"
}
```

This is the correction metadata, not a complete manifest. The same bytes retried under `r01` are a reconciled retry; different bytes require a new release. Alert on an existing delivery ID with different bytes. Versioned keys still do not deduplicate business records.

**Trade-offs and verification:** immutable releases simplify audit and replay but retain more bytes and require a rule for choosing the active revision. If the partner already guarantees unique immutable deliveries and corrections are handled separately, it may not need an additional revision scheme. In the correction case, replay `r01` and `r02` separately into an isolated target and prove which bytes and totals came from each; then try a conflicting write to `r01` and prove the original remains unchanged.

## 7. Who gets access? Separate the security planes

Do not treat “the Airflow role,” “the Snowflake role,” and “the bucket role” as one identity. Each system authorizes operations on resources it owns.

```mermaid
flowchart LR
    PROD[Producer workload identity] -->|write allowed prefix| IAM[Cloud IAM]
    IAM --> STORE[(Object storage)]
    VER[Verifier identity] -->|list and read allowed prefix| IAM
    SF[Snowflake storage integration identity] -->|read allowed location| IAM
    AF[Airflow service user] -->|allowed SQL privileges| RBAC[Snowflake RBAC]
    OP[Human operator] -->|DAG UI/API permissions| ARBAC[Airflow RBAC]
```

| Identity | Where permissions are created | Typical minimum responsibility |
| --- | --- | --- |
| Cloud deployer / key administrator | Cloud resource-management IAM and key-management roles | Provision storage, configure/scope policies and keys, and grant data access; not used by normal writers, readers, or DAG tasks |
| Producer | AWS IAM, GCP IAM, or Azure RBAC | Create objects under its assigned prefix; no broad read/delete unless required |
| Verifier | Cloud IAM | List/read the relevant delivery objects and manifest |
| Snowflake storage integration identity | Cloud IAM, configured through a Snowflake storage integration | Read the allowed external-stage location; cloud admin grants access to the generated/assumed identity |
| Snowflake deployer | Snowflake RBAC | Create/own integration or stage only as delegated; keep account-wide administration separate |
| Airflow Snowflake service user | Snowflake RBAC | Execute the required load command with privileges on the warehouse, stage, file format, and target objects as applicable |
| Airflow workload identity | Cloud IAM only if the DAG itself accesses storage | Read manifest or write files according to its explicit task; no storage permissions when Airflow only invokes Snowflake |
| Airflow human operator | Airflow's authorization/RBAC configuration | View or operate only the required DAGs; this does not grant cloud or Snowflake data privileges |

### 7.1 Two common Airflow designs

**Airflow only orchestrates Snowflake**

```text
Producer ── writes ──→ object storage
Snowflake ── reads ──→ object storage (storage integration)
Airflow ── starts SQL ──→ Snowflake (Snowflake connection)
```

Airflow connects to Snowflake and starts a load. Snowflake reads the external stage using its storage integration identity. Airflow does not need bucket access just because it starts the SQL command.

Provision the Snowflake SQL service user and its load role in Snowflake (for example, `SVC_AIRFLOW_ORDERS` and `ORDERS_LOAD_RUNNER`); scope the runtime to the warehouse, named load inputs, and specified raw table for the chosen command. The Snowflake deployer sets up integration trust and the stage with delegated privileges; the runtime does not need `ACCOUNTADMIN`, integration creation, or role-grant rights. Authorize human DAG actions separately in Airflow. With Snowpipe auto-ingest, Airflow is not required to trigger each file load.

**Airflow also publishes or verifies files**

```text
Airflow task ── cloud workload identity ──→ object storage
Airflow task ── Snowflake service user ───→ Snowflake
```

Use a distinct workload identity and grant only the cloud actions required by the task. Do not reuse Snowflake's storage identity for Airflow.

For example, an Airflow task that verifies a manifest needs read access to that control object and its declared data objects. It does not need write/delete privileges or unrelated prefixes. A separate extractor task that writes files may use a different cloud identity. If the writer is create-only and cannot read to resolve an ambiguous write, arrange a narrow verification identity instead of granting bucket-wide read.

### 7.2 Cloud-specific notes

| Provider | Private landing boundary and writer/reader permissions | Snowflake storage identity |
| --- | --- | --- |
| S3 | Block public access. Scope the writer's `s3:PutObject` and reader's `s3:GetObject` to the intended object resources. If discovery needs `s3:ListBucket`, scope it separately on the bucket with an appropriate prefix condition. Check any extra permissions required by the SDK's multipart path. | Assumes a customer IAM role. Set its trust policy using the Snowflake identity and external ID returned by `DESC INTEGRATION`, following the [S3 integration instructions](https://docs.snowflake.com/en/user-guide/data-load-s3-config). |
| GCS | Prefer uniform bucket-level access and public access prevention for a private landing zone. Use `roles/storage.objectCreator` for create-only publishers and a reader role such as `roles/storage.objectViewer` where its scope is appropriate. Use a separate bucket or a supported managed-folder boundary if broad bucket-scope access is unacceptable. | Exposes a Snowflake-managed service account. Grant it the load permissions on the intended location, independently of the producer and verifier accounts. |
| Azure Blob Storage | Disable anonymous blob access and use Microsoft Entra data-plane authorization. Scope `Storage Blob Data Reader` to the required container when practical. `Storage Blob Data Contributor` also allows deletes; if those are forbidden, use a narrower custom assignment and supported conditions, or a more isolated design. A management-plane role is not the same as a blob data role. | Uses a Snowflake-created service principal. Follow the [Azure integration instructions](https://docs.snowflake.com/en/user-guide/data-load-azure-config) for consent and the scoped data-plane grant. |

Cloud IAM does not create Snowflake database roles. Snowflake RBAC does not grant Airflow UI access. Airflow RBAC does not grant cloud object permissions.

**Encryption choice.** Provider-managed encryption at rest is a reasonable default when policy allows it. Use customer-managed keys when key control, separation of duties, rotation, or audit requirements justify owning the additional failure modes. In S3 with SSE-KMS, check the relevant uploader/reader permissions and KMS key policy (`kms:GenerateDataKey` and `kms:Decrypt` as required by the operation, including multipart uploads). For GCS CMEK, the Cloud Storage service agent uses the key; for Azure account CMK, the storage account's configured managed identity uses it. Do not assume every caller needs a direct key grant on every provider. Rotate in a test environment and prove the reader can still open **both** old and new objects in the replay window. Key access and object access must remain valid together.

### 7.3 Permissions verification

Test using each real workload identity, not an administrator:

| Test | Expected result |
| --- | --- |
| Producer creates an object under its assigned feed prefix | Success |
| Producer writes to another team's prefix | Denied |
| Producer deletes published data | Denied unless the source contract explicitly requires deletion |
| A second create-only write sends different bytes to an existing disposable key | Conflict; the existing bytes remain unchanged |
| Verifier lists/reads the expected manifest and data objects | Success |
| Verifier reads an unrelated disposable feed | Denied |
| Verifier attempts to modify an object | Denied |
| Snowflake reads through its integration | Success only for allowed locations |
| Airflow only starts a Snowflake load | Does not need direct bucket access |

Treat account IDs, service-account addresses, integration metadata, key IDs, and access policies as security-relevant configuration. Never commit credentials, private keys, access tokens, or customer data.

**Trap:** a successful download with a cloud admin login proves nothing about Snowflake's or the verifier's reader identity. Confirm which principal made the request, use the actual data path for the positive case, and run negative checks only against disposable authorized test targets. A client-side create-only flag is not an IAM permission: if preventing all overwrites is a requirement, enforce it through supported policies or retention controls and test them separately.

## 8. Worked example: three-file `orders` delivery

Start with the account-free path: generate files, run the verifier, then inject failures. The optional CLI path sends the **same bytes** to one private test destination. It assumes the destination and identities already exist; it does not provision infrastructure or require a Snowflake account. Use a provider's authenticated CLI or workload identity, not a long-lived key copied into a script.

### 8.1 Inputs and assumptions

- Feed: `orders`
- Batch: `orders-0042`
- Format: UTF-8 JSON Lines compressed with gzip
- Data: three objects of ten records each, for an independently expected total of 30
- Writer: a workload identity allowed to create objects in one batch prefix
- Reader: a distinct identity allowed to list/read that prefix
- Manifest: written last and contains the exact file list
- No Snowflake account is required to validate storage publication itself

Example object layout:

```text
landing/orders/arrival_date=2026-12-22/batch_id=orders-0042/data-0001.jsonl.gz
landing/orders/arrival_date=2026-12-22/batch_id=orders-0042/data-0002.jsonl.gz
landing/orders/arrival_date=2026-12-22/batch_id=orders-0042/data-0003.jsonl.gz
landing/orders/arrival_date=2026-12-22/batch_id=orders-0042/_manifest.json
```

### 8.2 Create and validate local input

From a new working directory, save the following as `generate_orders.py` and run `python3 generate_orders.py`. It creates deterministic sample records and a local **candidate** manifest; nothing has been published yet:

```python
import gzip
import hashlib
import io
import json
from pathlib import Path

root = Path("orders-0042")
root.mkdir(exist_ok=True)

manifest_files = []
for part in range(1, 4):
    records = [
        {
            "order_id": f"O-{part}-{row:04d}",
            "customer_id": f"C-{row % 20:03d}",
            "amount": round(10.0 + row / 100, 2),
            "event_time": "2026-12-22T09:00:00Z",
        }
        for row in range(1, 11)
    ]
    name = f"data-{part:04d}.jsonl.gz"
    path = root / name
    with path.open("wb") as raw_file:
        with gzip.GzipFile(
            filename="",
            mode="wb",
            fileobj=raw_file,
            mtime=0,
        ) as compressed:
            with io.TextIOWrapper(
                compressed,
                encoding="utf-8",
                newline="\n",
            ) as stream:
                for record in records:
                    stream.write(json.dumps(record, separators=(",", ":")) + "\n")

    digest = hashlib.sha256(path.read_bytes()).hexdigest()
    manifest_files.append(
        {
            "key": name,
            "records": len(records),
            "bytes": path.stat().st_size,
            "sha256": digest,
        }
    )

manifest = {
    "contract_version": 1,
    "feed": "orders",
    "batch_id": "orders-0042",
    "status": "complete",
    "files": manifest_files,
    "total_records": sum(item["records"] for item in manifest_files),
}
(root / "_manifest.json").write_text(
    json.dumps(manifest, indent=2) + "\n",
    encoding="utf-8",
)
```

Each setting has a purpose:

- `TextIOWrapper` writes UTF-8 JSON Lines into a gzip stream.
- `GzipFile(mtime=0, filename="")` makes the compressed sample reproducible across runs; production requirements may choose a different metadata policy.
- JSON Lines writes one independently parseable JSON object per line.
- `separators` removes optional whitespace; it is not required for correctness.
- The SHA-256 digest is calculated over the exact compressed bytes that will be uploaded.
- The manifest lists only data files; it is not included in its own file list.
- The sample's fixed timestamps and record counts make the exercise repeatable; production code should use source timestamps and validated batch metadata.

**Expected output on disk:** `orders-0042/` contains three `.jsonl.gz` files and `_manifest.json`. Run the [independent verifier](#84-independent-verifier) on this directory before uploading. The expectation of exactly three known keys and 30 records is intentional for this fixture; a dynamic production export might instead reconcile an independently expected window, count, or offset range.

### 8.3 Upload data first and manifest last

The storage SDK must provide a server-side create-only/precondition option if concurrent retries could target the same object key. The following pseudocode states the required behavior; the exact SDK call and permissions differ by cloud:

```python
for entry in manifest["files"]:
    put_or_reconcile(root / entry["key"], f"{prefix}/{entry['key']}")

confirm_source_scope_and_all_writes()
put_or_reconcile(root / "_manifest.json", f"{prefix}/_manifest.json")
```

`put_or_reconcile` means a server-side create-only write with the conflict/timeout decision from [Section 6.5](#65-failure-handling-pause-the-right-layer). It is not a universal SDK API. The independent reader must inspect the **published** manifest and data before any verify-first consumer acts on them.

**Why publish the manifest last?** It acts as a completion record for bounded multi-object delivery. A consumer that sees data objects but no manifest knows the batch has not passed the producer's publication protocol. It still must validate the manifest and files independently.

#### Optional cloud smoke check

Use an existing private, disposable destination, no active Snowflake pipe, and a fresh prefix on every clean run. Run in Bash. Set `prefix` to the batch object prefix and set the variables for **one** provider: `bucket` for S3/GCS, or `account` and `container` for Azure. Use a writer Cloud IAM identity for `put` and switch to the real reader identity for `get`; confirm the current CLI principal before each phase.

```bash
# Example prefix only; choose a fresh authorized test prefix on each run.
prefix=landing/orders/smoke-001/batch_id=orders-0042
```

Define `put` and `get` for the chosen provider:

**S3** ([AWS CLI `put-object`](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object.html)):

```bash
put() {
  aws s3api put-object --bucket "$bucket" --key "$prefix/$1" \
    --body "orders-0042/$1" --if-none-match '*'
}
get() {
  aws s3api get-object --bucket "$bucket" --key "$prefix/$1" "downloaded-orders/$1"
}
```

This uses single-request `PutObject` for the small exercise; a multipart writer must apply its conditional guard to the supported finalization operation, not just to individual parts.

**GCS** ([`gcloud storage cp`](https://cloud.google.com/sdk/gcloud/reference/storage/cp)):

```bash
put() {
  gcloud storage cp --if-generation-match=0 "orders-0042/$1" "gs://$bucket/$prefix/$1"
}
get() {
  gcloud storage cp --do-not-decompress "gs://$bucket/$prefix/$1" "downloaded-orders/$1"
}
```

The fixture is already compressed; do not add CLI compression flags. The download must preserve the stored bytes for checksum verification.

**Azure Blob Storage** ([Azure CLI blob reference](https://learn.microsoft.com/en-us/cli/azure/storage/blob)):

```bash
put() {
  az storage blob upload --auth-mode login --account-name "$account" \
    --container-name "$container" --name "$prefix/$1" --file "orders-0042/$1" \
    --if-none-match '*'
}
get() {
  az storage blob download --auth-mode login --account-name "$account" \
    --container-name "$container" --name "$prefix/$1" --file "downloaded-orders/$1"
}
```

The `--auth-mode login` flag keeps the example on Microsoft Entra data-plane authorization rather than using account keys.

From the fixture's parent directory, write the data first. The subshell stops on a failed upload; this smoke check deliberately does not implement automatic reconciliation:

```bash
(
  set -e
  for file in data-000{1,2,3}.jsonl.gz; do
    put "$file"
  done
  put _manifest.json
)
```

Switch to the reader identity. Use a fresh `downloaded-orders` directory so old local copies cannot mask a failed read:

```bash
(
  set -e
  mkdir downloaded-orders
  for file in _manifest.json data-000{1,2,3}.jsonl.gz; do
    get "$file"
  done
  python3 verify_orders.py downloaded-orders
)
```

Expected: `VERIFIED orders-0042: 30 records`. The CLI commands use the already-known test keys; a general batch reader obtains the candidate keys from a validated manifest. To test a conflict, try uploading different test bytes under an already-existing data key as writer and re-read the original as reader; it must still verify. Use a separate disposable prefix to test omitted files. For cleanup, have the authorized test administrator remove only the fixture objects under the precise test prefix (and retained versions if policy permits), or allow the test lifecycle to expire them. Do not grant the writer delete privileges just to clean up the exercise.

### 8.4 Independent verifier

Save as `verify_orders.py`. This small-fixture verifier checks the exact file set, stored bytes, JSON object syntax, and expected record count. It reads entire objects into memory; a production verifier must enforce size limits, stream where appropriate, and validate the full schema and empty-batch policy.

```python
import argparse
import gzip
import hashlib
import json
import zlib
from pathlib import Path


def reject_non_json_constant(value):
    raise ValueError(f"{value} is not a JSON value")


def count_jsonl_records_gzip(payload, key):
    try:
        text = gzip.decompress(payload).decode("utf-8")
    except (OSError, EOFError, zlib.error, UnicodeDecodeError) as exc:
        raise ValueError(f"{key}: cannot decode gzip UTF-8 data: {exc}") from exc
    lines = text.split("\n")
    if lines[-1] == "":
        lines.pop()
    for row, line in enumerate(lines, start=1):
        try:
            record = json.loads(line, parse_constant=reject_non_json_constant)
        except ValueError as exc:
            raise ValueError(f"{key}: invalid JSON at record {row}: {exc}") from exc
        if not isinstance(record, dict):
            raise ValueError(f"{key}: expected a JSON object at record {row}")
    return len(lines)


def verify_batch(manifest, expected_keys, expected_records, fetch_bytes):
    if (
        manifest.get("contract_version") != 1
        or manifest.get("feed") != "orders"
        or manifest.get("batch_id") != "orders-0042"
    ):
        raise ValueError("unexpected delivery identity or contract version")
    if manifest.get("status") != "complete":
        raise ValueError("batch is not marked complete")

    declared_keys = [item["key"] for item in manifest["files"]]
    declared_set = set(declared_keys)
    if len(declared_keys) != len(declared_set):
        raise ValueError("manifest contains duplicate object keys")
    if declared_set != expected_keys:
        missing = sorted(expected_keys - declared_set)
        unexpected = sorted(declared_set - expected_keys)
        raise ValueError(
            f"manifest key mismatch: missing={missing}, unexpected={unexpected}"
        )
    if manifest["total_records"] != expected_records:
        raise ValueError("manifest total differs from the independently expected total")

    observed_records = 0
    for item in manifest["files"]:
        payload = fetch_bytes(item["key"])
        if payload is None:
            raise FileNotFoundError(f"manifest object is missing: {item['key']}")
        if len(payload) != item["bytes"]:
            raise ValueError(f"byte count mismatch: {item['key']}")
        if hashlib.sha256(payload).hexdigest() != item["sha256"]:
            raise ValueError(f"checksum mismatch: {item['key']}")
        count = count_jsonl_records_gzip(payload, item["key"])
        if count != item["records"]:
            raise ValueError(f"record count mismatch: {item['key']}")
        observed_records += count

    if observed_records != manifest["total_records"]:
        raise ValueError("batch total does not match manifest")
    return observed_records


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("directory", type=Path)
    root = parser.parse_args().directory
    with (root / "_manifest.json").open(encoding="utf-8") as file:
        manifest = json.load(file)

    def fetch_local(key):
        try:
            return (root / key).read_bytes()
        except FileNotFoundError:
            return None

    keys = {f"data-{part:04d}.jsonl.gz" for part in range(1, 4)}
    count = verify_batch(manifest, keys, 30, fetch_local)
    print(f"VERIFIED orders-0042: {count} records")
```

Run `python3 verify_orders.py orders-0042`. The expected identity, file set, and total are fixed by the fixture, independent of the manifest. A cloud adapter should return `None` only for a confirmed not-found result and let permission, network, and service errors surface distinctly. On S3, a `HEAD` for a nonexistent object may return `403` rather than `404` if the caller lacks `s3:ListBucket`; keep that result ambiguous rather than treating it as permission to write.

The verifier does not test unique `order_id` values, numeric conversion, or source export completeness. A valid empty batch is a separate production contract case; this fixture intentionally requires 30 records.

### 8.5 Expected and failure outcomes

| Test | Expected result |
| --- | --- |
| All three data objects and valid manifest exist | Prints `VERIFIED orders-0042: 30 records` |
| Manifest omits one of the three expected keys | Verification fails with the missing key; batch is not ready |
| Manifest describes a different batch or declares a total of 20 | Verification fails even if the manifest is readable |
| Manifest lists an object that is absent from storage | Verification fails with `FileNotFoundError`; batch is not ready |
| Manifest is absent | Batch is not ready, even if some data objects exist |
| Reader has no permission | The storage adapter surfaces access denied, not missing object |
| Uploaded bytes differ from manifest | Size or checksum verification fails |
| Same key is uploaded again with different bytes | Conditional create fails; producer must classify retry versus correction |
| One JSON line is invalid | Parse/contract validation fails before the batch is marked consumable |

**Reproduce without a cloud account:** work in copies of the generated directory. Move the third data file out of one copy and run the verifier; it must name the missing key. In another copy, change a byte without changing file length; verification must fail on the checksum. For a syntax-only test, generate a gzip object with one malformed line and update that copy's declared size and checksum: the byte checks now pass, but the JSON check must still fail. Restore the original input and verify 30 records again. These tests are separate from the live authorization checks in Section 7.

## 9. Production case studies

Each case uses the same review sequence: context, theory, alternatives, trap, Bad approach, mechanism, Good approach, code/configuration, trade-offs, monitoring, debugging, verification, and an architecture insight. Values are illustrative unless explicitly sourced.

### Case 1: Kafka telemetry creates excessive small files

#### Context and requirements

An event topic receives a continuous stream. Each closed file can be consumed independently; there is no requirement to release all partitions together. The consumer needs recent data, but each output file incurs object operations and downstream discovery/load overhead. Each Kafka partition has its own offsets, and the latest consumed position in one partition says nothing about another.

#### Theory and alternatives

1. **One object per event:** simplest event-to-file mapping, poor object granularity.
2. **Rotate by record count or size:** bounds object size and usually increases visibility latency.
3. **Rotate by size or elapsed time:** bounds both file size and wait time, but may create small objects during low traffic.
4. **Direct streaming to the destination:** may be preferable when the freshness SLA is tighter than a file-based flow can reasonably provide.

#### Trap

“Lower latency is always better, so configure the connector to commit as frequently as possible.”

#### Bad approach

```properties
# Illustrative anti-pattern: extremely small flush threshold.
flush.size=1
```

The connector may create a large number of tiny objects. That increases object counts and downstream file handling; it may also make Snowflake loading less efficient. This consequence depends on traffic, connector behavior, and downstream workload, so measure it rather than assuming a universal threshold.

#### Good approach

Use the connector's documented rotation controls and choose thresholds from observed event size, per-writer arrival rate, and the freshness budget. Here is an **illustrative partial configuration** for Confluent Platform's S3 Sink when bounded wall-clock buffering matters more than the connector's exactly-once guarantee. It assumes an existing connector, topic, destination, converters, and storage identity.

```properties
flush.size=25000
rotate.interval.ms=-1
rotate.schedule.interval.ms=60000
timezone=UTC
```

`flush.size` is a record-count trigger, not a byte threshold. With the example's observed 200 compressed bytes per record, 25,000 records would be about 5 MB; different content/encoding changes that estimate. `rotate.interval.ms` uses the timestamp extractor and can wait for a later record to cross the boundary; it is not an idle wall-clock timer. `rotate.schedule.interval.ms` uses a wall-clock schedule, which addresses sparse traffic, but still does not guarantee end-to-end availability within 60 seconds during processing or storage failures. Confluent documents that the scheduled rotation option can invalidate its exactly-once guarantee; use this design only with an explicit retry and downstream deduplication policy. If deterministic file commits are required, test supported partitioning and rotation without the schedule, and check if visibility during idle periods still meets the requirement.

Run a controlled comparison on the same event sample and arrival pattern:

| Measurement | Small-file configuration | Candidate configuration |
| --- | --- | --- |
| p50/p95 event-to-object visibility | Measure | Measure |
| Objects created per hour | Measure | Measure |
| Median and p95 compressed object size | Measure | Measure |
| Connector lag and retry count | Measure | Measure |
| Downstream load time and failed files | Measure | Measure |

**Recovery mechanism:** a crash around file commit can leave an object visible while the consumer group's progress is not durably updated. A restart can reconsume that range; do not infer success solely from lower lag or an existing file. Preserve source IDs or offsets where supported and reconcile the output against the input. File-level exactly-once is also not a business guarantee: two independently produced Kafka messages can carry the same logical event ID.

#### Trade-offs

- **More frequent commits:** lower visibility delay; more objects and potentially more downstream overhead.
- **Larger thresholds:** fewer objects and potentially better bulk behavior; more buffering and larger retry units.
- **Time rotation:** bounds low-volume waiting; can generate small files when traffic is sparse.
- **Size/record rotation:** predictable file volume; visibility depends on traffic if no time bound exists.
- **Direct streaming:** lower-latency option in some designs; changes client, checkpoint, and operating responsibilities.

#### Monitoring, debugging, and verification

Monitor consumer lag, connector/task status, last successful object time, object count/size distribution, retry/error logs, and downstream freshness. If lag rises while no files appear, inspect connector task failures, storage permissions, rotation conditions, and commit behavior in that order.

**Verification:** replay the same finite Kafka sample with the small-file and candidate configurations. Include a burst and a single record followed by an idle period, and measure event-to-object visibility for both. Restart after a file is committed but before progress is confirmed, then compare the expected sample identities and observed per-partition progress; account for all input events and show how any repeats are identified and handled. Treat Kafka retention as part of the recovery budget, not an unlimited replay source.

> **Architecture insight:** choose file rotation from both the producer's freshness objective and the consumer's efficient load shape. A connector's file-commit guarantee is not automatically a business-level exactly-once guarantee.

### Case 2: PostgreSQL CDC must preserve updates and deletes

**Context:** `orders` already has rows when the integration starts. New writes must continue during bootstrap, and a deleted order must eventually disappear from current state. The object store must retain enough change evidence for replay.

**Theory:** Debezium takes an initial consistent snapshot then continues with committed changes from PostgreSQL's write-ahead log (WAL). The logical replication slot tracks the source log stream; a log sequence number (LSN) is a position, not an order ID. Debezium's progress publishing to Kafka and the storage sink's progress consuming Kafka are separate. A healthy Debezium task does not prove that the storage sink is caught up.

| Alternative | When it fits | What you own |
| --- | --- | --- |
| Debezium → Kafka → storage sink | Kafka already has consumers, or several teams need independent fan-out/replay | Snapshot, slot, connector, topics/retention, storage commit, and both lag signals |
| Managed CDC → object storage | Storage is the principal destination and the service meets ordering, delete, and recovery requirements | Verify service capabilities, output semantics, log retention, and replay limits; less connector infrastructure |
| Incremental SQL extracts | The source exposes a reliable watermark and tie-breaker, and deletes are not required or recorded separately | Query load, overlap/deduplication, and explicit handling of hard deletes and clock/watermark assumptions |

**Trap:** “The query returns only changed orders, so it is equivalent to ordered CDC.”

**Bad approach:**

```sql
-- Illustrative polling extract; not equivalent to log-based CDC.
SELECT *
FROM orders
WHERE updated_at > :last_seen_timestamp;
```

Concurrent updates with equal/coarse timestamps, clock assumptions, pagination, and hard deletes can create gaps unless the extraction protocol explicitly handles them.

**Good approach (connector configuration sketch):**

```json
{
  "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
  "plugin.name": "pgoutput",
  "database.hostname": "<managed-secret-or-private-host>",
  "database.dbname": "<database>",
  "topic.prefix": "orders-cdc",
  "slot.name": "orders_cdc_slot",
  "publication.autocreate.mode": "filtered",
  "table.include.list": "public.orders",
  "snapshot.mode": "initial"
}
```

This is a configuration sketch, not a turnkey deployment. Add authentication, TLS, network, publication/replication permissions, connector-version-specific settings, topic policy, and a tested storage sink. Keep secrets in the connector platform's secret facility, not in the JSON committed to Git.

| Setting | Why it is present | What to verify |
| --- | --- | --- |
| `plugin.name=pgoutput` | Use PostgreSQL's native logical decoding with a publication | Logical replication is enabled and the chosen service supports it |
| `slot.name=orders_cdc_slot` | Stable, dedicated slot for this connector's source stream | Slot ownership, health, and how long WAL can remain available while the connector is down |
| `publication.autocreate.mode=filtered` and `table.include.list=public.orders` | Limit the capture to this table in the sketch | If a DBA owns publications, provision one explicitly and configure the connector accordingly instead of broadening runtime permissions |
| `snapshot.mode=initial` | Build initial state when starting without offsets, then stream changes | Prove writes made during bootstrap are represented and that a normal restart resumes with existing progress rather than rebuilding the snapshot |
| `topic.prefix=orders-cdc` | Provides a stable Kafka namespace for the connector output | Topic names, key partitioning, retention, and which topic the sink is subscribed to |

**Why it works:** keep the primary key, operation, source position, and any additional ordering metadata needed by your source contract in the file. An existing order can appear as a snapshot read (`op=r`), then as an update (`op=u`), then as a delete (`op=d`). The delete envelope conveys a business deletion; it is not the same as a subsequent null Kafka tombstone used for compaction. Configure transforms and the sink to preserve the delete signal even if null messages are ignored. Do not treat the latest file arrival or an LSN alone as a universally unique event identity.

**Trade-offs:** CDC captures changes and ordering information but requires keeping the source slot and both runtimes healthy. If Debezium stops advancing, retained WAL can grow; if the storage sink stops, Kafka lag can grow even while PostgreSQL capture is healthy. A managed service reduces runtime ownership but may limit format, backfill, and order controls. If the required source position is no longer available, an ordinary retry cannot recover the missing history; escalate and use a documented resnapshot and reconciliation procedure, rather than resetting offsets to “now.”

**Verification:** use a disposable source table and a dedicated test slot. Put one order in the snapshot; after bootstrap, commit an insert, update, and delete in a known sequence. Compare the source actions with the events and landed files, including the delete key and operation. Stop the sink while capture continues, then prove Kafka lag grows and drains after restart without unexplained gaps. Separately observe slot status and retained WAL with the database operator; confirm the slot returns to its normal operating range after capture resumes.

> **Architecture insight:** track recovery at both durable boundaries. A healthy CDC source does not prove its changes reached the landing zone, and consumer lag alone says nothing about a delete filtered out of the payload.

### Case 3: A paginated REST API fails halfway through a window

**Context:** `orders-0042` covers one fixed export window. The API reports 30 expected records across three pages. The process must recover from a page-two failure without losing orders or publishing two batches for the same window.

**Theory:** a `200 OK` response applies to one request/page. A page cursor says how to fetch the next page of this export; the committed progress marker says where the next complete extraction can safely start. A cursor, page number, and `next` URL are not interchangeable. An `updated_since` watermark also needs a tie-breaker or an agreed overlap/deduplication strategy if changes can share timestamps.

**Trap:** “A successful request that returns a cursor means the extraction finished.”

**Bad approach:**

```python
page = api.fetch_page(export_id, cursor=None)
write_page("data-0001.jsonl.gz", page["items"])
save_checkpoint(page["next_cursor"])
```

This may advance the checkpoint after the first page while later pages were never fetched or published.

**Good approach:** use one stable export and a durable publisher. This is orchestration code with API and storage adapters, not a standalone REST client. For this example the API returns `items`, `next_cursor` (`None` on the terminal page), and a terminal `checkpoint_after` agreeing with the requested window. The export ID and independent total come from the source control record.

```python
def extract_window(api, delivery, progress, batch_id, export_id, window, expected_total):
    manifest = delivery.find_committed_manifest(batch_id, export_id, window)
    if manifest is None:
        cursor = None
        seen_cursors = set()
        files = []
        total = 0

        for page_number in range(1, 101):  # Illustrative safety limit
            page = api.fetch_page(export_id, cursor=cursor)
            items = page["items"]
            if items:
                key = f"data-{page_number:04d}.jsonl.gz"
                files.append(delivery.put_or_reconcile(batch_id, key, items))
                total += len(items)

            next_cursor = page["next_cursor"]
            if next_cursor is None:
                if page["checkpoint_after"] != window.end or total != expected_total:
                    raise ValueError(f"{batch_id}: source scope or record total mismatch")
                break
            if next_cursor in seen_cursors:
                raise ValueError(f"{batch_id}: repeated page cursor")
            seen_cursors.add(next_cursor)
            cursor = next_cursor
        else:
            raise ValueError(f"{batch_id}: page limit reached before the terminal page")

        manifest = delivery.publish_manifest_once(batch_id, export_id, window, files, total)

    delivery.verify_as_reader(manifest, expected_total)
    progress.commit_if_current(window.start, window.end, batch_id)
    return manifest
```

`api.fetch_page` validates the response and retries eligible network/temporary service errors within a budget. Respect `Retry-After` on rate limiting when supplied; authentication failures, changed schemas, repeated cursors, and exhausted retries must surface as failures. `find_committed_manifest` returns `None` only for confirmed absence and rejects a conflicting export/window. `put_or_reconcile` writes or proves the same bytes; `publish_manifest_once` uses a conditional write or reconciles the already published metadata. The checkpoint update compares the previous position atomically and accepts a repeat only if this exact window was already committed by this batch. The page number limit is a guard against a broken pagination contract, not the definition of completeness.

**What happens on page two:** file one can remain safely in storage, but there is no manifest and no progress update. Retry the stable export; a matching first file is reused, then the remaining pages are fetched. If the process dies after publishing, a retry verifies the published files and finishes the checkpoint step. If the API cannot reproduce the original export, use the isolated-attempt design in [Section 6.2](#62-retries-corrections-and-replay) rather than mixing pages.

**Webhook alternative:** use when the source supports events and the latency target requires it. Acknowledge only after the event is durably accepted according to the source's retry contract. Webhook delivery still needs idempotency, replay, and reconciliation against the source if completeness is required.

**Trade-offs:** polling is simple to schedule and can support backfill if the API exposes history, but consumes API quota and may add latency. Webhooks reduce polling delay but require an always-available receiver, durable acceptance, event deduplication, and a reconciliation path.

**Monitoring and verification:** record the last fully completed window, page count, API error class/rate-limit responses, and manifest publication result; do not log raw tokens or partner payloads. Simulate failure on page two; expect one published data object, no manifest, and unchanged progress. Retry and prove three files and 30 records, with a single logical checkpoint transition. Then simulate a crash between manifest and checkpoint and show that the retry does not fetch another export or write a second manifest.

> **Architecture insight:** progress is a commit boundary. Advance a source cursor/offset only according to a protocol that makes the corresponding data recoverable and verifiably published.

## 10. Monitoring: detect missing or unhealthy deliveries

No single metric proves data completeness. Use several layers with separate ownership:

| Layer | Signals | Strength | Limitation |
| --- | --- | --- | --- |
| Cloud storage metrics | Request counts/errors/latency, bytes, object counts where available | Shows storage-service behavior and access failures | Does not know which business batch should have arrived |
| Cloud audit/data-access logs | Caller identity and object operation evidence, when enabled and configured | Useful for security investigation and “who accessed what?” | May be disabled by default for data events, high-volume, delayed, or billable depending on provider/configuration |
| Producer/connector logs and metrics | Source lag, retries, task state, last successful write, offsets/cursors | Locates source-to-writer failures | “Write succeeded” is not an independent proof of a complete readable delivery |
| Delivery verifier | Expected `batch_id`, manifest, file set, sizes, checksums, record counts, readability | Directly checks the delivery contract | Must itself be scheduled, monitored, and permissioned |
| Downstream Snowflake load history | Loaded files/rows and load errors | Proves what Snowflake attempted/loaded | Belongs to the next stage; it cannot replace storage-side completeness checks |

### 10.1 Minimum delivery metrics

For every feed, define the meaning and owner of:

- `last_expected_delivery_at`;
- `last_manifest_published_at`;
- `last_verified_complete_at`;
- missing file count;
- checksum/parse/contract failures;
- producer retry and terminal failure counts;
- source lag or extraction-window lag;
- verifier run success and age;
- object count and size distribution;
- quarantine/correction/replay counts.

Set alert thresholds from the feed's delivery cadence, allowed lateness, and response objective. Do not reuse “five minutes” as a universal threshold. Define how a valid empty delivery is represented so an empty batch is not confused with a failed producer.

#### Worked alert policy for `orders`

Assume the daily batch is due at `10:00 UTC`, with 15 minutes of allowed delay. The verifier is scheduled every 5 minutes. These are illustrative policy settings, not cloud defaults.

| Alert | Example condition | Who responds and what clears it |
| --- | --- | --- |
| `delivery_overdue` | After `10:15 UTC`, the independently expected batch has no successful verification | If the manifest is absent, route to producer on-call; if present but never evaluated, route to verifier on-call. A known verification failure is routed by reason below instead of paging twice. Keep the SLO miss recorded even after the batch verifies. |
| `delivery_incomplete` | The manifest is present, but a declared object is confirmed missing, mismatched, or unreadable after the relevant retries | Route by reason: producer for missing/conflicting data, cloud IAM for denied reads, producer/contract owner for bad content. Clear on successful verification of the repaired delivery or its approved replacement. |
| `verifier_stale` | No completed verifier check/heartbeat for more than 10 minutes, even if nothing arrived | Verifier on-call checks the scheduler, runtime, and telemetry. A healthy verifier may report “waiting for delivery”; loss of its heartbeat is a separate incident. |
| `load_not_reconciled` | A verified batch misses its load deadline or the required files/rows do not agree | Snowflake loader on-call checks the statement or pipe history. Clear only when results reconcile; a successful verifier run is not enough. |

Build the expected-delivery schedule independently of producer logs. Otherwise, when the producer never runs, no batch record is created and there is nothing to alert on. In contrast, an allowed empty batch still has a verified completion record and is not overdue. Store high-cardinality evidence (`batch_id`, object key, request ID, query or pipe ID, expected/observed counts, reason) in structured logs or a delivery ledger; use bounded labels such as feed and reason in metrics. Mask tokens and private payloads.

**Bad approach:** alert only on upload errors. A dead extractor emits neither uploads nor errors, and a 29-row load can still look green. **Good approach:** track delivery deadlines, verification health, and load reconciliation independently. This takes a scheduler, ownership, and an alert policy, but each signal points to the boundary that failed.

**Verification:** suppress today's producer run, publish a test manifest with one missing file, then stop the verifier in separate test windows. Expect three different signals. Restore each component and verify the corresponding alert clears without clearing unrelated failures or erasing an SLO miss.

### 10.2 Provider monitoring considerations

- **Amazon S3:** daily storage metrics and request metrics have different behavior; request metrics may need explicit configuration. CloudTrail S3 data events are a separate audit choice and can have additional cost. Check the current AWS documentation and account configuration.
- **Google Cloud Storage:** Cloud Monitoring can show service metrics. Cloud Audit Logs Data Access logging is disabled by default for most services and may add log volume/cost; enable it at the appropriate organization/folder/project scope if required.
- **Azure Blob Storage:** configure Azure Monitor diagnostic settings for the needed resource logs/metrics and destination; diagnostic collection and retention have their own cost and access controls.

These provider observations are operational guidance, not a claim that any monitoring setting is enabled in a reader's account.

## 11. Debugging runbook

Start with the business batch ID and expected delivery time. Keep the first investigation read-only.

| Symptom | Investigation order | Evidence of resolution |
| --- | --- | --- |
| No batch arrived | Time zone and schedule → source/connector run → source lag/checkpoint → exact account/bucket/container/prefix | Expected manifest and objects appear and verifier passes |
| Manifest exists but file is missing | Read the exact manifest key as the reader → inspect publisher logs → check early publication → inspect retention/delete history | Exact expected bytes are recovered under the permitted policy or an explicit correction verifies |
| Admin sees object but reader cannot read it | Retry as reader identity → check scope/prefix and list-vs-read permission → check encryption key permission | Reader can read the expected object; unauthorized prefix remains denied |
| Same key has unexpected bytes | Compare batch/revision, provider version/generation, metadata, manifest digest, and write audit | Classify as retry/correction/overwrite and preserve a clear lineage record |
| Kafka lag rises and storage has no recent objects | Connector/task state → write errors → authentication/permissions → rotation thresholds → commit/offset state | Lag falls, new objects verify, restart/retry semantics are understood |
| CDC is delayed | Connector status → source log position → replication slot/WAL retention → Kafka sink and storage | Lag returns within objective; WAL retention remains bounded |
| REST extraction has fewer records than expected | Page/cursor history → HTTP errors and rate limits → per-page object writes → checkpoint commit order → manifest | Full window is republished/verified without advancing past missing pages |
| Files verify but Snowflake has no rows | Preserve storage evidence → verify stage URL/integration/access → inspect `COPY`/pipe definition and Snowflake load history | Snowflake load succeeds; this is a downstream investigation, not a storage verification result |
| Snowflake loaded fewer rows than expected | Compare per-file manifest counts with `COPY` result/history → inspect rejects and `ON_ERROR` → determine which rows already landed | Controlled correction or isolated replay reconciles the accepted material without duplicating raw rows in the published result |

#### Incident walkthrough: the third file is not readable

1. **Identify the affected delivery.** Record the feed, expected window, `batch_id`, control location, and last known verifier result. Confirm the region/account and environment before changing anything.
2. **Reproduce the exact read.** Using the verifier identity, read the manifest, then fetch the third object's exact key from it. Avoid using the admin console as the only evidence. Record the status and request ID; do not dump file contents into the incident channel.
3. **Classify what failed.** A confirmed not-found result points to publisher state, a wrong key, or deletion/retention. A `403` may hide absence or indicate a policy/key problem; do not relabel it “not found.” A readable object with a mismatching digest is a different incident; compare the exact version and intended bytes, not just sizes or ETags.
4. **Recover only at the failing boundary.** Fix the narrow grant if readers were denied. For an absent or conflicting file, preserve the current evidence and follow [the publication failure procedure](#65-failure-handling-pause-the-right-layer). Do not re-run the whole Snowflake load to diagnose a missing object.
5. **Prove recovery.** Run the same reader check and record three expected files and 30 records. If downstream already attempted the load, reconcile it separately before releasing the batch. Verify the scheduled checker/alert recovered and leave the incident history intact.

Do not delete source objects during debugging unless the replay and retention policy explicitly permits it.

## 12. Retention, lifecycle, and cost

Object lifecycle policy is not a substitute for a replay design. Determine:

1. How long can a delivery problem remain undetected?
2. How much time does the team need to investigate and fix it?
3. How long must source files remain available for replay, audit, or regulation?
4. Which objects are safe to expire: data, manifests, versions, incomplete multipart uploads, temporary files?
5. Who approves deletion and how is it audited?

Set retention so it covers the agreed detection, investigation, and replay window, then validate lifecycle rules on a non-production prefix. Versioning can aid recovery but also retains storage and does not replace a business correction policy. Immutability/WORM controls are appropriate only when retention obligations justify the operational constraints.

| Control | When it helps | Risk / proof to collect |
| --- | --- | --- |
| Expire temporary objects and abandoned uploads | Staging files and multipart parts should not accumulate indefinitely | Use separate rules/scopes from published data; check that a long-running valid upload is not expired before it can finish |
| Transition to a cheaper storage class | Older deliveries are rarely accessed and retrieval still meets the replay deadline | Check minimum-duration and retrieval charges, plus restore/rehydration time for classes that require it. Keep data online if incident recovery cannot wait. |
| Versioning or soft delete | Recover from accidental overwrite/deletion during an agreed window | Costs include retained versions. Prove you can identify and restore the exact intended bytes. It is not a business correction protocol or a substitute for access controls. |
| Immutable retention / legal hold | Policy requires published evidence cannot be removed or replaced for a period | Can prevent ordinary deletion and even test cleanup; involve policy owners before enabling it. Check its interaction with lifecycle and separate it from disposable/unpublished data. |

**Worked policy (illustrative):** detection can take 1 day, diagnosis and repair up to 3, and replay/comparison another 2 after repair. If those stages can occur sequentially, keep the exact version readable for at least 6 days; a 14-day online window leaves margin. If finance needs to replay for 90 days, retain data **and the manifest, authorized reader path, and required key versions** for 90 days. If older objects move to a tier that requires restore, test that the oldest covered object can be read within the agreed recovery time. Do not set expiry from the business event date unless that is explicitly the policy; a delayed delivery can arrive with an old event date.

**Bad approach:** keep manifests 90 days but expire their data in 7, or archive immediately to optimize the storage bill. The batch still looks discoverable but cannot be replayed on time. **Good approach:** use the same release identity in lifecycle and replay inventories. Expire test data intentionally and verify that the oldest retained delivery still opens from its original manifest using the actual reader. A process that lists retained names but never reads them cannot prove replayability.

Cost review should include stored bytes, object count/request volume, log and metric ingestion, retrieval/restore, replication, network egress, and retained versions. Measure the chosen feed; do not invent a universal price or cost-per-file.

## 13. Architecture decision checklist

Before choosing the producer and storage design, answer:

- What is the source contract: full snapshot, CDC, incremental API, or event stream?
- What freshness objective and late-arrival tolerance apply?
- What is the unit of delivery: object, batch, source offset range, or extraction window?
- How are updates, deletes, corrections, and duplicates represented?
- Which component writes files, and who owns its runtime and credentials?
- Where is source progress recorded, and what is the crash/retry commit order?
- Does a consumer need an atomic multi-file batch? If yes, how is completion declared?
- What is the file format, codec, schema contract, target size, and rotation policy?
- Who can write, read, list, overwrite, delete, and administer each prefix?
- Which identity does Snowflake use, and does Airflow actually need cloud access?
- How will missing, incomplete, unreadable, corrupt, or late deliveries be detected?
- Which logs/metrics must be enabled, who can read them, and what do they cost?
- How long must source data remain replayable? Who can authorize purge?
- What evidence proves success without incorrectly claiming Snowflake has loaded the data?

### Self-check

1. Why does an object listing not prove a multi-file delivery is complete?
2. Why are Kafka offsets, uploaded objects, manifests, and business-event IDs separate identities?
3. What does a REST extractor do if page two fails after page one was written?
4. Why might a storage verifier see `403` while an administrator can read the object?
5. When is a manifest useful, and when is it unnecessary overhead?
6. Which requirements would make direct streaming preferable to file landing?
7. What should be monitored to detect that the verifier itself stopped running?
8. If all three files verify and Snowflake accepts 29 of 30 records, which status is safe to report and what still blocks publication?
9. After the third upload times out, what evidence separates a safe retry from a conflict?

## 14. Scope and verification status

Examples in this guide are educational and must be adapted to the selected provider, connector version, API contract, security policy, and Snowflake account. The local Python sample can be validated without cloud credentials. Provider-specific IAM, conditional write, lifecycle, audit, and integration behavior must be verified against current official documentation and tested in a controlled cloud account before production.

The account-free fixture checks delivery shape, readability, and content integrity; it does not exercise a live upload, Snowflake load, or cloud permissions. The optional CLI path and provider-specific configuration must be tested separately in an authorized test environment.

## 15. Further reading

### Snowflake

- [Preparing data files for loading](https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare)
- [`COPY INTO` error handling](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table)
- [`COPY_HISTORY`](https://docs.snowflake.com/en/sql-reference/functions/copy_history)
- [Snowpipe error notifications](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-errors)
- [Storage integration SQL reference](https://docs.snowflake.com/en/sql-reference/sql/create-storage-integration)
- [Configure an integration for Amazon S3](https://docs.snowflake.com/en/user-guide/data-load-s3-config)
- [Configure an integration for Google Cloud Storage](https://docs.snowflake.com/en/user-guide/data-load-gcs-config)
- [Configure an Azure container for loading](https://docs.snowflake.com/en/user-guide/data-load-azure-config)

### Cloud storage

- [Amazon S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [Amazon S3 `HeadObject` authorization and status codes](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html)
- [Amazon S3 server-side encryption with AWS KMS keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
- [Amazon S3 CloudWatch monitoring](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudwatch-monitoring.html)
- [Amazon S3 CloudTrail data events](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging.html)
- [Google Cloud Storage upload preconditions](https://cloud.google.com/storage/docs/request-preconditions)
- [Google Cloud Storage IAM roles](https://cloud.google.com/storage/docs/access-control/iam-roles)
- [Google Cloud Storage customer-managed keys](https://cloud.google.com/storage/docs/encryption/using-customer-managed-keys)
- [Configure Data Access audit logs](https://cloud.google.com/logging/docs/audit/configure-data-access)
- [Azure Blob conditional headers](https://learn.microsoft.com/en-us/rest/api/storageservices/specifying-conditional-headers-for-blob-service-operations)
- [Azure Blob data role assignments](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
- [Azure Storage customer-managed keys](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)
- [Azure Blob Storage monitoring](https://learn.microsoft.com/en-us/azure/storage/blobs/monitor-blob-storage)

### Producers and orchestration

- [Confluent S3 Sink connector configuration](https://docs.confluent.io/kafka-connectors/s3-sink/current/configuration_options.html)
- [Debezium PostgreSQL connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- [Airflow HTTP operators and pagination](https://airflow.apache.org/docs/apache-airflow-providers-http/stable/operators.html)
- [Airflow Snowflake connection](https://airflow.apache.org/docs/apache-airflow-providers-snowflake/stable/connections/snowflake.html)
