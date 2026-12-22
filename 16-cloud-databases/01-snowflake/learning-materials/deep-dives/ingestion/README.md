# Ingestion Deep Dives

This track expands the path from a producer to data that Snowflake can safely consume. It complements the [Snowflake ingestion overview](../Snowflake_ingestion.md): the overview remains the entry point, while these documents explain the surrounding systems, decisions, and failure modes in depth.

## Learning order

1. [Files in object storage: publish, verify, and operate](01_files_in_object_storage.md) — learn how Kafka, database CDC, and REST extractors publish files to S3, Google Cloud Storage, or Azure Blob Storage; design access, file layout, completeness checks, monitoring, and recovery.
2. [Late data, corrections, and replay across the ingestion pipeline](02_late_data_corrections_and_replay.md) — handle late arrivals and source corrections from immutable object delivery through Snowflake raw and dbt models.
3. [Hands-on: Publish and verify a delivery in Azure Blob Storage](03_hands_on_azure_blob_delivery.md) — build a Kafka-shaped three-file batch, publish it to a private container, verify it with a separate reader identity, and exercise failure cases.
4. **Coming next: Snowflake external stages and storage integrations** — connect Snowflake to cloud storage with narrow trust and least-privilege access.
5. **Coming next: Batch loading with `COPY INTO`** — validate, load, monitor, and replay files.
6. **Coming next: Snowpipe and Snowpipe Streaming** — choose and operate automated file or row-oriented ingestion.

The first guide stops when files are safely published and independently verified. It does not claim that Snowflake has loaded those files. Follow the later guides for stage access and Snowflake load history.

## How to use this track

- **Junior:** follow the definitions, diagrams, and worked examples; explain who writes each object and how a complete batch is identified.
- **Middle:** reproduce the checks, least-privilege identities, and failure recovery for a selected cloud and source.
- **Senior:** compare delivery guarantees, retry behavior, observability, and operational costs against the source contract.
- **Architect:** use the decision criteria to choose ownership boundaries, recovery windows, cloud access, and service objectives.

All guides are available to every learner. These lenses recommend depth; they do not gate content.
