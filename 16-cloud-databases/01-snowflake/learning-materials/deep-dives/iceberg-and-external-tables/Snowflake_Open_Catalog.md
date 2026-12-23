# Snowflake Open Catalog

> **Product lifecycle note (reviewed 2026-10-29):** Current Snowflake documentation says new customers cannot create their first Snowflake Open Catalog account; existing customers can continue using Open Catalog and create additional accounts. For new customers who need external-engine access to Snowflake-managed Iceberg tables, Snowflake currently recommends Horizon Catalog. Open Catalog remains relevant to existing deployments and to designs where it is the actual remote catalog authority. Verify the supported path for your account before implementation.

## 1. Why This Topic Matters

Teams often hear three similar phrases and mix them together:

- Snowflake-managed Iceberg
- externally managed Iceberg
- Snowflake Open Catalog

They are related, but they are not the same thing.

The first two are table-governance patterns inside Snowflake architecture.

Open Catalog is something different.

It is a managed REST catalog service for Apache Iceberg.

That means Open Catalog is not just another table flavor.

It is a catalog-layer product that can sit between multiple engines.

At architect level, this matters because the real design question is often:

- where should the Iceberg control plane live?

Open Catalog is one answer to that question.

---

## 2. What Open Catalog Is

Snowflake Open Catalog is a managed implementation of the Apache Iceberg REST catalog protocol.

Snowflake describes it as a managed service for Apache Polaris.

In practical terms, Open Catalog provides:

- a central metadata authority for Iceberg tables
- REST-compatible access for multiple query engines
- centralized RBAC for catalog, namespace, and table access
- optional credential vending for table storage access

Mental model:

- Iceberg table format defines how table metadata works
- catalog defines where the current metadata pointer is managed
- Open Catalog is one managed implementation of that catalog layer

That is why Open Catalog should be compared first to:

- Glue catalog
- REST catalog services
- Unity-like catalog layers

not first to:

- native Snowflake tables

---

## 3. Why It Sits Between Managed And Externally Managed Iceberg

Open Catalog is the bridge topic because it can participate in both directions.

### Direction 1: Open Catalog as the external catalog

In this model:

- Open Catalog is the metadata authority
- Snowflake queries a table registered in Open Catalog by creating an externally managed Iceberg table

Here Open Catalog belongs conceptually with externally managed Iceberg.

### Direction 2: Open Catalog as a sync target for Snowflake-managed Iceberg

In this model:

- Snowflake still owns the table as a Snowflake-managed Iceberg table
- Snowflake syncs that table into an external catalog in Open Catalog
- external engines can query the synced table through Open Catalog

Here Open Catalog belongs conceptually near Snowflake-managed Iceberg.

That is why Open Catalog is a bridge concept, not only a subtopic of one side.

```mermaid
flowchart LR
    SMI["Snowflake-managed Iceberg<br/>Snowflake is authority"] -->|"Direction 2: sync outward"| OC["Snowflake Open Catalog<br/>managed Apache Polaris REST catalog"]
    OC -->|"Direction 1: Snowflake reads"| EMI["Externally managed Iceberg<br/>table in Snowflake"]
    ENG["Spark, Trino, Flink"] <-->|"Iceberg REST API"| OC
```

Open Catalog sits in the middle: Snowflake can push its own tables into it, or pull tables that other engines own out of it. The direction tells you who the metadata authority is.

---

## 4. Core Concepts

### 4.1 Catalog

A catalog is the top-level metadata container.

Open Catalog supports:

- internal catalogs
- external catalogs

Internal catalog means:

- Open Catalog manages the catalog itself
- engines interact through Open Catalog as the catalog authority

External catalog means:

- another provider is the source of the catalog
- tables are synced into Open Catalog
- in the current Snowflake docs, the Snowflake external catalog is the key example

### 4.2 Namespace

Open Catalog uses namespaces to organize tables.

Namespaces are closest to schemas, but Open Catalog also supports nested namespaces.

This is important because namespace structure affects:

- object naming
- interoperability
- access-control scoping
- how Snowflake database and schema names map into Open Catalog paths

### 4.3 Service principal

Open Catalog access is built around service principals, not Snowflake users.

This is a major architecture difference.

Engines connect to Open Catalog through service principals.

### 4.4 Principal roles and catalog roles

Open Catalog RBAC is two-layered:

- catalog roles hold privileges on catalogs, namespaces, and tables
- principal roles are assigned to service principals

This is not identical to Snowflake's access model.

If your team ignores this distinction, the security model will be misunderstood.

### 4.5 Credential vending

Open Catalog can vend temporary storage credentials to engines.

This is important because it can centralize:

- metadata authorization
- storage access authorization

But it also creates a strict requirement:

- table storage directories must not overlap in dangerous ways

Otherwise a principal with access to one table may reach another table's files.

---

## 5. Open Catalog Versus Other Control Planes

### Open Catalog vs Snowflake-managed Iceberg

Snowflake-managed Iceberg answers:

- Snowflake should own the table metadata control plane

Open Catalog answers:

- a shared REST-catalog control plane should exist outside any one query engine

These can work together when Snowflake-managed tables are synced into Open Catalog.

### Open Catalog vs externally managed Iceberg

Externally managed Iceberg in Snowflake is the table-registration pattern.

Open Catalog is one possible external catalog behind that pattern.

So the relationship is:

- externally managed Iceberg = Snowflake-side access pattern
- Open Catalog = possible remote control plane that Snowflake connects to

### Open Catalog vs Glue

Both can act as external metadata authorities.

Open Catalog is stronger when:

- you want a REST-native, multi-engine service with centralized RBAC and service-principal model

Glue is often the natural choice when:

- AWS-centered Spark or lakehouse tooling already uses Glue as the platform default

---

## 6. Main Architecture Modes

### 6.1 Mode A: Query Open Catalog tables from Snowflake

This is the read path.

Open Catalog owns the table registration.

Snowflake creates an externally managed Iceberg table that points to Open Catalog.

Representative integration example:

```sql
CREATE OR REPLACE CATALOG INTEGRATION open_catalog_int
  CATALOG_SOURCE = POLARIS
  TABLE_FORMAT = ICEBERG
  CATALOG_NAMESPACE = 'analytics'
  REST_CONFIG = (
    CATALOG_URI = 'https://org-account.snowflakecomputing.com/polaris/api/catalog'
    CATALOG_NAME = 'central_catalog'
  )
  REST_AUTHENTICATION = (
    TYPE = OAUTH
    OAUTH_CLIENT_ID = 'my-client-id'
    OAUTH_CLIENT_SECRET = 'my-client-secret'
    OAUTH_ALLOWED_SCOPES = ('PRINCIPAL_ROLE:ALL')
  )
  ENABLED = TRUE;
```

Representative table registration:

```sql
CREATE ICEBERG TABLE analytics.orders_oc
  CATALOG = 'OPEN_CATALOG_INT'
  EXTERNAL_VOLUME = 'LAKEHOUSE_EXT_VOL'
  CATALOG_TABLE_NAME = 'orders'
  AUTO_REFRESH = TRUE;
```

Representative query:

```sql
SELECT order_date, COUNT(*) AS orders_cnt
FROM analytics.orders_oc
GROUP BY order_date
ORDER BY order_date;
```

Important nuance:

- in this pattern, the Snowflake table is a read-only externally managed representation of the Open Catalog table

```mermaid
flowchart LR
    SP["Spark ETL<br/>service principal"] -->|commits| OC["Open Catalog<br/>internal catalog central_catalog"]
    SP -->|"writes files"| ST["Object storage<br/>metadata and data files"]
    OC -->|"current metadata pointer"| ST
    subgraph SF["Snowflake"]
        T["analytics.orders_oc<br/>read-only, AUTO_REFRESH"]
        CI["Catalog integration<br/>CATALOG_SOURCE = POLARIS"]
    end
    T --> CI
    CI -->|"OAuth as a service principal"| OC
    T -->|"external volume"| ST
```

In Mode A, Snowflake is a reader with its own service principal. Writers and maintenance live with the other engines.

### 6.2 Mode B: Sync Snowflake-managed Iceberg to Open Catalog

This is the publish path.

Snowflake remains the producer authority for the table.

Open Catalog becomes the external access layer for other engines.

Representative catalog integration:

```sql
CREATE OR REPLACE CATALOG INTEGRATION my_open_catalog_int
  CATALOG_SOURCE = POLARIS
  TABLE_FORMAT = ICEBERG
  REST_CONFIG = (
    CATALOG_URI = 'https://org-account.snowflakecomputing.com/polaris/api/catalog'
    CATALOG_NAME = 'snowflake_publish_catalog'
  )
  REST_AUTHENTICATION = (
    TYPE = OAUTH
    OAUTH_CLIENT_ID = 'my-client-id'
    OAUTH_CLIENT_SECRET = 'my-client-secret'
    OAUTH_ALLOWED_SCOPES = ('PRINCIPAL_ROLE:ALL')
  )
  ENABLED = TRUE;
```

Representative sync configuration:

```sql
ALTER DATABASE analytics_db
  SET CATALOG_SYNC = 'MY_OPEN_CATALOG_INT';
```

Representative table creation:

```sql
CREATE OR REPLACE ICEBERG TABLE analytics_db.open_catalog.orders_publish (
  order_id NUMBER,
  order_date DATE,
  net_amount NUMBER(18,2)
)
CATALOG = 'SNOWFLAKE'
EXTERNAL_VOLUME = 'PUBLISH_EXT_VOL';
```

Important nuance:

- changes made in Snowflake are synchronized to Open Catalog
- other engines can query through Open Catalog
- synced Snowflake-managed tables are read-only in Open Catalog

```mermaid
flowchart LR
    subgraph SF["Snowflake - producer authority"]
        DB["analytics_db<br/>CATALOG_SYNC = MY_OPEN_CATALOG_INT"]
        T["orders_publish<br/>CATALOG = SNOWFLAKE"]
    end
    DB --> T
    T -->|"writes data and metadata"| ST["External volume storage"]
    T -->|"syncs table registration"| OC["Open Catalog external catalog<br/>read-only for other engines"]
    OC -->|"points to Snowflake-written metadata"| ST
    TR["Trino or Spark"] -->|"reads via REST"| OC
    TR -->|"reads files"| ST
```

In Mode B, the arrows reverse: Snowflake writes, Open Catalog advertises, and other engines read. It is a publish channel, not a multi-writer table.

### 6.3 Mode C: Open Catalog as a multi-engine governance plane

This is the broader platform model.

In this mode you think less about one table and more about:

- one central REST catalog service
- multiple engines using service principals
- centralized access control and possibly credential vending

This is the mode where Open Catalog behaves like a true platform product, not only a connector.

### 6.4 Key takeaways from the read and publish workflows

| Question | Mode A: Snowflake reads from Open Catalog | Mode B: Snowflake publishes to Open Catalog |
|---|---|---|
| Who creates the source table? | Spark connects directly to `central_catalog` and creates `analytics.orders`. Snowflake registers `orders_oc` as a reference to it. | Snowflake creates `analytics_db.open_catalog.orders_publish`. Spark or Trino reads the published table without creating it. |
| Who commits snapshots and tracks the current metadata? | Spark commits through Open Catalog, which is the authority for `orders`. | Snowflake commits and remains the authority because the table uses `CATALOG = 'SNOWFLAKE'`. |
| What type of catalog is it in Open Catalog? | `central_catalog` is **internal** to Open Catalog, but **external** to the Snowflake SQL engine. | `snowflake_publish_catalog` is **external** in Open Catalog because Snowflake controls the source table. |
| How do readers get updates? | `AUTO_REFRESH` polls the external catalog for metadata changes to the registered table. | `CATALOG_SYNC` publishes the registration and metadata updates. External engines read the same files without receiving a second copy of the data. |
| What access does Snowflake need to storage in these examples? | Read access through `LAKEHOUSE_EXT_VOL`. | Write access through `PUBLISH_EXT_VOL`; the publisher and external readers have separate catalog credentials. |

- **A data file is not a registered Iceberg table.** A plain Parquet file can be queried through a stage or used as input when Spark creates an Iceberg table. Putting a file in S3 does not register it or include it in an Iceberg snapshot. The Mode A registration expects an existing Iceberg table.
- **Read the SQL settings as separate decisions.** `CATALOG` identifies the authority for the table; `EXTERNAL_VOLUME` controls where Snowflake accesses the files. In Mode B, `CATALOG_SYNC` names the integration for publication, and that integration's `CATALOG_NAME` identifies the existing destination catalog. Creating the integration alone neither creates that catalog nor enables sync. `CATALOG = 'SNOWFLAKE'` does not require the files to be stored by Snowflake.
- **Catalog access and storage access are independent checks.** OAuth and catalog roles control operations on the catalog. An external volume or catalog-vended credentials provide access to the underlying files. Seeing a table in a catalog listing does not prove that the engine can read its files.
- **Discovery is not refresh.** `AUTO_REFRESH` on `orders_oc` does not register other tables in Snowflake. Likewise, `catalog_sync_name` confirms Mode B's configured destination, not that an external engine can read the latest snapshot. Verify publication by querying the table from the external engine.
- **The service is not the protocol.** Snowflake Open Catalog is a managed service based on Apache Polaris. AWS Glue Data Catalog is a different provider that also supports the Iceberg REST API. If Glue is the catalog authority, Snowflake can connect to Glue directly; Open Catalog is not an intermediary.

For the complete lab steps, see [Scenario 1: Query a table registered in Open Catalog](./Snowflake_Open_Catalog_cookbook.md#3-scenario-1-query-a-table-registered-in-open-catalog-from-snowflake) and [Scenario 2: Sync Snowflake-managed Iceberg to Open Catalog](./Snowflake_Open_Catalog_cookbook.md#4-scenario-2-sync-snowflake-managed-iceberg-to-open-catalog).

---

## 7. Directory Layout And Storage Discipline Matter

Open Catalog docs are very explicit about storage-layout discipline.

Rules that matter:

- a directory should contain files for one table only
- namespace hierarchy should align with directory hierarchy
- overlapping directory locations are dangerous, especially with credential vending

Why this matters:

- access control can leak across tables if paths overlap badly
- sync and discoverability become harder to reason about
- operational cleanup becomes risky

Architectural rule:

- storage layout is part of your security model, not just your file organization style

---

## 8. Security Model

Open Catalog security is important enough to study separately from SQL.

### 8.1 Service-principal-first model

Engines connect using service principals.

That means your real security units are not analysts or developers directly.

They are:

- Spark ETL principal
- Snowflake pipeline principal
- Trino BI principal
- Flink ingestion principal

This is actually good platform design because access becomes workload-oriented.

### 8.2 RBAC model

The model is:

- privileges are granted to catalog roles
- catalog roles are granted to principal roles
- principal roles are attached to service principals

Architect takeaway:

- this is a control-plane security system, not only a table registration convenience

```mermaid
flowchart LR
    SP["Service principal<br/>example: spark_etl_principal"] -->|"is assigned"| PR["Principal role<br/>example: spark_etl_role"]
    PR -->|"is granted"| CR1["Catalog role<br/>example: sales_writer"]
    PR -->|"is granted"| CR2["Catalog role<br/>example: analytics_reader"]
    CR1 -->|holds| P1["Privileges on catalog, namespace, table"]
    CR2 -->|holds| P2["Privileges on catalog, namespace, table"]
```

Privileges never attach directly to a principal. Changing what a workload can do means changing which catalog roles its principal role holds.

### 8.3 Credential vending

Credential vending can remove the need to separately manage storage credentials for engines.

That is powerful.

But only if you respect path isolation.

If table directories overlap, credential vending can widen storage access accidentally.

```mermaid
sequenceDiagram
    participant E as Engine
    participant OC as Open Catalog
    participant ST as Object storage
    E->>OC: Authenticate as service principal (OAuth)
    OC-->>E: Access token for its principal roles
    E->>OC: Load table orders and request vended credentials
    OC->>OC: Check catalog role privileges on the table
    OC-->>E: Metadata location plus temporary credentials for the table location
    E->>ST: Read files under the table directory
    Note over E,ST: If directories overlap, the same credentials can reach files of another table
```

The engine never holds long-lived storage keys. The scope of each temporary credential is only as tight as your directory layout.

---

## 9. When To Use Open Catalog

Open Catalog can be a fit when an eligible existing deployment already uses it as the shared REST catalog or when it is the remote catalog authority for an Iceberg ecosystem. Its service-principal and catalog-role model can govern multiple engines.

For new Snowflake customers whose requirement is only to expose Snowflake-managed Iceberg to external engines, start by evaluating Horizon Catalog. Do not select Open Catalog as the default new-customer path without first verifying account onboarding and current product guidance.

Open Catalog is weaker when:

- Snowflake-only consumption is the real use case
- native Snowflake tables solve the problem already
- the team has no operational maturity for multi-engine governance
- another catalog such as Glue already exists and is working well enough

---

## 10. When Not To Use It

Do not use Open Catalog only because it sounds more open or more modern.

Avoid it when:

- you do not need a shared catalog control plane
- there is no real multi-engine consumer story
- the team cannot maintain namespace, storage, and principal-role discipline
- you are trying to avoid making a clearer ownership decision between Snowflake-managed and externally managed designs

Open Catalog does not remove architecture decisions.

It makes them more explicit.

---

## 11. Open Catalog Versus Horizon Catalog

Snowflake documents Horizon Catalog as the current external-engine access path for Snowflake-managed Iceberg and recommends it for new customers. Open Catalog remains a distinct catalog product and may remain appropriate for existing deployments or when it is the selected external catalog authority.

Before choosing, identify whether the requirement is external access to Snowflake-owned tables or a shared external metadata authority. Then verify onboarding eligibility, cloud/region support, access-control behavior, and current feature limitations.

This is exactly the kind of architect-level comparison teams often skip.

```mermaid
flowchart TD
    Q{"What is the real requirement?"}
    Q -->|"External engines read Snowflake-managed Iceberg"| H["Evaluate Horizon Catalog first<br/>recommended for new customers"]
    Q -->|"Shared catalog authority across engines"| N{"Existing Open Catalog deployment?"}
    N -->|Yes| OC["Open Catalog remains a candidate"]
    N -->|No| ALT["Compare other available catalogs<br/>new customers cannot create a first Open Catalog account"]
    H --> V["Verify onboarding, region, access control, limitations"]
    OC --> V
    ALT --> V
```

Split the question first: exposing Snowflake-owned tables is a different problem from choosing a shared catalog authority. Every branch ends with verifying current product guidance.

---

## 12. Architecture Decision Heuristics

Choose Open Catalog when:

- you want a central REST catalog service
- you want Snowflake and non-Snowflake engines to share one governed catalog endpoint
- service-principal-driven governance is a feature, not a burden
- you need a bridge between Snowflake-managed publish patterns and externally managed read patterns

Prefer Snowflake-managed Iceberg without Open Catalog when:

- Snowflake remains the true owner and external-engine access is not required

Prefer externally managed Iceberg without emphasizing Open Catalog when:

- another external catalog such as Glue is already the real control plane

Prefer native Snowflake tables when:

- Snowflake is the only serious engine and simplicity is worth more than openness

---

## 13. Interview-Ready Summary

Strong short answer:

> Snowflake Open Catalog is not just another Snowflake table type. It is a managed Iceberg REST catalog service. Architecturally, it sits between Snowflake-managed and externally managed Iceberg patterns because Snowflake can either sync Snowflake-managed Iceberg tables into Open Catalog for external-engine access, or Snowflake can query tables registered in Open Catalog through externally managed Iceberg definitions. The real decision is whether the platform needs a shared catalog control plane with centralized RBAC and service-principal governance.

Architect takeaway:

- Open Catalog is about catalog-layer governance
- it is a bridge between producer-owned and external-catalog-owned Iceberg patterns
- its hardest parts are not SQL, but ownership, RBAC, storage isolation, and multi-engine operational discipline