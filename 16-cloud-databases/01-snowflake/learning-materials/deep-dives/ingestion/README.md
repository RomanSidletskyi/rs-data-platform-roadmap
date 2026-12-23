# Ingestion Deep Dives

This track expands the path from a producer to data that Snowflake can safely consume. It complements the [Snowflake ingestion overview](../Snowflake_ingestion.md): the overview remains the entry point, while these documents explain the surrounding systems, decisions, and failure modes in depth.

## Learning order

1. [Files in object storage: publish, verify, and operate](01_files_in_object_storage.md) — learn how Kafka, database CDC, and REST extractors publish files to S3, Google Cloud Storage, or Azure Blob Storage; design access, file layout, completeness checks, monitoring, and recovery.
2. [Late data, corrections, and replay across the ingestion pipeline](02_late_data_corrections_and_replay.md) — handle late arrivals and source corrections from immutable object delivery through Snowflake raw and dbt models.
3. [Hands-on: Publish and verify a delivery in Azure Blob Storage](03_hands_on_azure_blob_delivery.md) — build a Kafka-shaped three-file batch, publish it to a private container, verify it with a separate reader identity, and exercise failure cases.
4. [Snowflake Stage: storage access, integrations, and production boundaries](04_stage_and_storage_integration.md) — connect Snowflake to the Azure lab delivery, compare internal and external stages, and design least-privilege access, diagnostics, and migration.
5. [Snowflake file formats: contracts, parsing, and production rollout](05_file_formats_and_parsing.md) — define versioned CSV, JSON, and Parquet parser contracts for Azure and AWS.
6. [`COPY INTO`: verified batches, automation, and recovery](06_copy_into_batch_loading.md) — schedule exact-file loads only after independent batch verification; persist per-file outcomes and replay safely.
7. [Snowpipe: automated file ingestion on Azure and AWS](07_snowpipe_file_auto_ingest.md) — route finalized-object events to Snowpipe and gate downstream publication on batch reconciliation.
8. [Snowpipe Streaming: direct SDK ingestion, Kafka, and production recovery](08_snowpipe_streaming.md) — stream rows directly with no Kafka or stage in the first lab; then compare SDK, Kafka Connector v4, and archive-backed recovery with SLOs and cost models.

The storage guides stop when files are safely published and independently verified. The Stage guide proves Snowflake access without loading a table; the file-format and loading guides cover parsing, load results, monitoring, and history. Start at §1 in the Streaming guide if your source produces rows rather than files.

## How to use this track

- **Junior:** follow the definitions, diagrams, and worked examples; explain who writes each object and how a complete batch is identified.
- **Middle:** reproduce the checks, least-privilege identities, and failure recovery for a selected cloud and source.
- **Senior:** compare delivery guarantees, retry behavior, observability, and operational costs against the source contract.
- **Architect:** use the decision criteria to choose ownership boundaries, recovery windows, cloud access, and service objectives.

All guides are available to every learner. These lenses recommend depth; they do not gate content.
