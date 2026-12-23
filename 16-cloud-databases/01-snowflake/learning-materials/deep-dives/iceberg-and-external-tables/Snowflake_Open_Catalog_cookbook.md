# Snowflake Open Catalog Cookbook

> This cookbook covers existing Snowflake Open Catalog deployments and cases where Open Catalog is the remote Iceberg catalog authority. Current Snowflake guidance recommends Horizon Catalog for new customers whose only requirement is external-engine access to Snowflake-managed Iceberg. Verify onboarding and feature availability before following these recipes.

## 1. How To Use This File

This file is the practical companion to `Snowflake_Open_Catalog.md`.

The theory file explains what Open Catalog is.

This file explains:

- how to use Open Catalog as a query path
- how to use Open Catalog as a sync target
- how to think about service principals and RBAC in operational terms
- when Horizon Catalog is the simpler path

The point is to make Open Catalog concrete enough to design with it.

---

## 2. Scenario Map

This cookbook covers six scenarios:

1. Query an Open Catalog table from Snowflake.
2. Sync Snowflake-managed Iceberg tables into Open Catalog.
3. Design service-principal and RBAC flows for multiple engines.
4. Use credential vending safely with clean storage paths.
5. Decide whether Horizon Catalog is a better fit for external-engine access.
6. Decide how to onboard a new engine.

```mermaid
flowchart TD
    S{"Who owns the table metadata?"}
    S -->|"Open Catalog"| S1["Scenario 1<br/>query Open Catalog table from Snowflake"]
    S -->|Snowflake| H{"Is external-engine read access the only need?"}
    H -->|Yes| S5["Scenario 5<br/>evaluate Horizon Catalog first"]
    H -->|"No, Open Catalog is the shared catalog"| S2["Scenario 2<br/>sync Snowflake-managed Iceberg"]
    S1 --> S3["Scenario 3<br/>service principals and RBAC"]
    S2 --> S3
    S3 --> S4["Scenario 4<br/>credential vending and path safety"]
    NEW["New engine arrives"] --> S6["Scenario 6<br/>engine onboarding decision"]
```

Scenario numbers in the diagram follow the section headings below. Both Open Catalog paths converge on the same security work: principals, roles, and path layout.

---

## 3. Scenario 1: Query A Table Registered In Open Catalog From Snowflake

### 3.1 Overview

This example shows how **Snowflake can query an Iceberg table registered in Snowflake Open Catalog** without copying its data into a native Snowflake table. From Snowflake's perspective, this is an *externally managed Iceberg table*: Open Catalog is the authority for its current state.

On the Snowflake side, there are three steps:

1. Create a **catalog integration** to connect Snowflake to Open Catalog.
2. Create an **Iceberg table object** in Snowflake that references the existing table in the catalog.
3. Run a SQL query against the Snowflake table object.

**Simplified architecture:**

```text
                    Table metadata
Snowflake  ───────────────────────────► Open Catalog
   │                                      │
   │                                      │ Pointer to the current
   │                                      │ Iceberg metadata
   │                                      ▼
   └──────────── Read files ───────────► Object storage
                                         S3 / ADLS / GCS
                                         ├── metadata files
                                         └── data files
```

**Open Catalog** holds the table registration and a pointer to its current Iceberg metadata. **S3** stores the data and metadata files. **Snowflake** runs the query, and the **external volume** gives Snowflake access to those files.

### 3.2 What must exist before running the Snowflake SQL

Assume the data engineering team has already created the source table using Spark. In Open Catalog, it appears as:

```text
central_catalog
└── analytics
    └── orders
```

To run the Snowflake SQL, you need:

1. An existing Open Catalog account and an internal catalog named `central_catalog`.
2. An `analytics` namespace with an Iceberg table named `orders` registered in it. A plain Parquet file in S3 is not enough for this workflow.
3. A service connection with read access to the catalog for Snowflake.
4. An external volume named `LAKEHOUSE_EXT_VOL` in Snowflake with access to the table files in S3.
5. A Snowflake database and schema for `orders_oc`, plus the required privileges and a warehouse to run queries.

In this scenario, `CREATE ICEBERG TABLE ... CATALOG_TABLE_NAME = 'orders'` **does not create the source `orders` table in Open Catalog**. It creates a Snowflake table object that you can use to query the existing table.

### 3.3 Set up Snowflake Open Catalog: from S3 to SELECT

**First, create an empty `central_catalog` in Snowflake Open Catalog. Then use Spark to create `analytics.orders` in that catalog. Finally, link the existing table in Snowflake so you can query it.** AWS Glue is not required.

> **Before starting from scratch:** According to the [Snowflake documentation](https://docs.snowflake.com/en/user-guide/opencatalog/create-open-catalog-account), organizations that have never had a Snowflake Open Catalog account cannot create their first one. Snowflake recommends Horizon Catalog for new customers. Follow the steps below if you have access to an existing Open Catalog account. If an eligible organization needs another account, an `ORGADMIN` can create it under **Snowsight → Admin → Accounts → + Account → Create Snowflake Open Catalog Account**.

#### 1. In AWS: prepare an S3 bucket and two IAM roles

For this lab, use a dedicated bucket, `s3://my-iceberg-lab-bucket/`, in the same AWS region as your Snowflake and Open Catalog accounts. Replace the example bucket name with your own.

| IAM role | Purpose |
|---|---|
| `open-catalog-s3-rw` | Open Catalog uses this role to issue temporary credentials that let Spark read and write the table files. |
| `snowflake-s3-ro` | The Snowflake account uses this role through an **external volume** to read the same files. |

Both roles need permissions to read objects and inspect the bucket (`s3:GetObject`, `s3:GetObjectVersion`, `s3:ListBucket`, `s3:GetBucketLocation`). Give `open-catalog-s3-rw` additional permissions to write and delete objects. Scope the permissions to the lab bucket. The **permissions policy** defines what the role can do in S3; the **trust policy** defines who can assume it. Complete each trust policy after the corresponding service provides its IAM identity and external ID.

#### 2. In Open Catalog: create `central_catalog`

Sign in to the **Open Catalog account**, not the Snowflake account where you will run `SELECT`. As a service admin, go to **Catalogs → + Create** and enter:

| Field | Value |
|---|---|
| Name | `central_catalog` |
| External | **Off**. This creates an *internal catalog* in which Open Catalog manages table registration. |
| Storage Provider | `S3` |
| Default base location | `s3://my-iceberg-lab-bucket/` |
| S3 role ARN | The ARN of `open-catalog-s3-rw`. |

After creating the catalog, open **Storage Details** and copy the **IAM user ARN** and **External ID**. In the AWS trust policy for `open-catalog-s3-rw`, allow that IAM user to call `sts:AssumeRole` with `sts:ExternalId` set to the copied value. See the [example trust policy](https://docs.snowflake.com/en/user-guide/opencatalog/create-catalog#step-5-grant-the-iam-user-permissions-to-access-bucket-objects).

**At this point, `central_catalog` exists, but `orders` does not.**

#### 3. In Open Catalog: create two service connections

Under **Connections → + Connection**, create two separate service connections. Each generates its own **Client ID and Client Secret**. Store them in a secrets manager because you cannot retrieve the secret after closing the dialog.

| Connection | Principal role | Access |
|---|---|---|
| `spark-writer` | `spark_writer` | Creates the namespace and table and writes data. |
| `snowflake-reader` | `sf_reader` | Discovers and reads the table without write privileges. |

A service connection alone **does not grant access** to `central_catalog`. Go to **Catalogs → central_catalog → Roles**, create two **catalog roles**, and use **Grant to Principal Role** to assign each to its corresponding principal role:

- For `spark_writer`, use `CATALOG_MANAGE_CONTENT` in this dedicated lab catalog.
- For `sf_reader`, grant only catalog discovery and table read privileges: `CATALOG_READ_PROPERTIES`, `NAMESPACE_LIST`, `NAMESPACE_READ_PROPERTIES`, `TABLE_LIST`, `TABLE_READ_PROPERTIES`, and `TABLE_READ_DATA`. Do not grant create or write privileges.

The service principal receives a principal role, and the catalog role defines which operations that principal can perform in `central_catalog`. See the [Open Catalog access control model](https://docs.snowflake.com/en/user-guide/opencatalog/access-control).

#### 4. In Spark: create the source Iceberg table `orders`

This example uses **PySpark 3.5 / Scala 2.12**. Before starting a new Spark session, set `OC_SPARK_CLIENT_ID` and `OC_SPARK_CLIENT_SECRET` using the **`spark-writer` credentials**. Set `uri` to the REST endpoint for your **Open Catalog account**.

```python
import os

from pyspark.sql import SparkSession

uri = "https://<org>-<open-catalog-account>.snowflakecomputing.com/polaris/api/catalog"
credential = f"{os.environ['OC_SPARK_CLIENT_ID']}:{os.environ['OC_SPARK_CLIENT_SECRET']}"
iceberg_version = "1.10.2"

spark = (
    SparkSession.builder.appName("open-catalog-orders-lab")
    .config(
        "spark.jars.packages",
        f"org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:{iceberg_version},"
        f"org.apache.iceberg:iceberg-aws-bundle:{iceberg_version}",
    )
    .config("spark.redaction.regex", "(?i)secret|password|token|access[.]key|credential")
    .config("spark.sql.catalog.oc", "org.apache.iceberg.spark.SparkCatalog")
    .config("spark.sql.catalog.oc.type", "rest")
    .config("spark.sql.catalog.oc.uri", uri)
    .config("spark.sql.catalog.oc.oauth2-server-uri", f"{uri}/v1/oauth/tokens")
    .config("spark.sql.catalog.oc.warehouse", "central_catalog")
    .config("spark.sql.catalog.oc.credential", credential)
    .config("spark.sql.catalog.oc.scope", "PRINCIPAL_ROLE:spark_writer")
    .config("spark.sql.catalog.oc.header.X-Iceberg-Access-Delegation", "vended-credentials")
    .getOrCreate()
)

spark.sql("CREATE NAMESPACE IF NOT EXISTS oc.analytics")

spark.sql("""
    CREATE TABLE oc.analytics.orders (
        order_id BIGINT,
        order_date DATE
    )
    USING iceberg
    TBLPROPERTIES ('format-version' = '2')
""")

spark.sql("""
    INSERT INTO oc.analytics.orders VALUES
        (101, DATE '2026-01-10'),
        (102, DATE '2026-01-10'),
        (103, DATE '2026-01-11')
""")

spark.sql("SHOW TABLES IN oc.analytics").show()
```

This is where **Spark creates the source table**. `oc` is the local catalog name in Spark, and `spark.sql.catalog.oc.warehouse` selects `central_catalog` in the remote service. It is **not a Snowflake compute warehouse**. After `INSERT`, the files are in S3 and the table appears under `central_catalog → analytics → orders` in Open Catalog.

The lab uses three sample rows so you do not have to configure access to a source `orders.parquet` file.

#### 5. In Snowflake: configure access to the files and the catalog

**File access: `LAKEHOUSE_EXT_VOL`**

In a Snowflake worksheet, create an external volume that points to the same S3 bucket:

```sql
CREATE EXTERNAL VOLUME lakehouse_ext_vol
  STORAGE_LOCATIONS = ((
    NAME = 'lab_s3'
    STORAGE_PROVIDER = 'S3'
    STORAGE_BASE_URL = 's3://my-iceberg-lab-bucket/'
    STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::<aws-account-id>:role/snowflake-s3-ro'
  ))
  ALLOW_WRITES = FALSE;

DESC EXTERNAL VOLUME lakehouse_ext_vol;
```

Copy **`STORAGE_AWS_IAM_USER_ARN`** and **`STORAGE_AWS_EXTERNAL_ID`** from the `DESC` output. Add them to the trust policy for `snowflake-s3-ro` as in step 2, **but do not reuse the IAM values from Open Catalog**: the Snowflake account is now the one accessing S3.

```sql
SELECT SYSTEM$VERIFY_EXTERNAL_VOLUME('LAKEHOUSE_EXT_VOL');
```

For a read-only volume, this check does not read a test file. The `SELECT` in the next step verifies that Snowflake can actually read the table files. See [Configure an external volume for Amazon S3](https://docs.snowflake.com/en/user-guide/tables-iceberg-configure-external-volume-s3).

**Catalog access: `OPEN_CATALOG_INT`**

Use the **Client ID and Client Secret from `snowflake-reader`**, not the Spark credentials:

```sql
CREATE CATALOG INTEGRATION open_catalog_int
  CATALOG_SOURCE = POLARIS
  TABLE_FORMAT = ICEBERG
  CATALOG_NAMESPACE = 'analytics'
  REST_CONFIG = (
    CATALOG_URI = 'https://<org>-<open-catalog-account>.snowflakecomputing.com/polaris/api/catalog'
    CATALOG_NAME = 'central_catalog'
    ACCESS_DELEGATION_MODE = EXTERNAL_VOLUME_CREDENTIALS
  )
  REST_AUTHENTICATION = (
    TYPE = OAUTH
    OAUTH_CLIENT_ID = '<snowflake-reader-client-id>'
    OAUTH_CLIENT_SECRET = '<snowflake-reader-client-secret>'
    OAUTH_ALLOWED_SCOPES = ('PRINCIPAL_ROLE:sf_reader')
  )
  ENABLED = TRUE;

SELECT SYSTEM$LIST_ICEBERG_TABLES_FROM_CATALOG('OPEN_CATALOG_INT');
```

If the last query returns `orders`, **Snowflake can discover the table in Open Catalog**. This does not verify access to the table files in S3. To check namespace discovery separately, run `SELECT SYSTEM$LIST_NAMESPACES_FROM_CATALOG('OPEN_CATALOG_INT');`. Do not store real secrets in Git or in a shared worksheet.

#### 6. In Snowflake: link and query `orders`

Select an existing warehouse and run:

```sql
CREATE DATABASE IF NOT EXISTS iceberg_lab;
CREATE SCHEMA IF NOT EXISTS iceberg_lab.analytics;

CREATE ICEBERG TABLE iceberg_lab.analytics.orders_oc
  CATALOG = 'OPEN_CATALOG_INT'
  EXTERNAL_VOLUME = 'LAKEHOUSE_EXT_VOL'
  CATALOG_TABLE_NAME = 'orders'
  AUTO_REFRESH = TRUE;

SELECT order_date, COUNT(*) AS orders_cnt
FROM iceberg_lab.analytics.orders_oc
GROUP BY order_date
ORDER BY order_date;
```

Expected result:

| ORDER_DATE | ORDERS_CNT |
|---|---:|
| 2026-01-10 | 2 |
| 2026-01-11 | 1 |

**What you set up:** Spark created `orders` in `central_catalog.analytics`. Snowflake uses `OPEN_CATALOG_INT` to **find the current table metadata** and `LAKEHOUSE_EXT_VOL` to **read the files**. `ICEBERG_LAB.ANALYTICS.ORDERS_OC` is the **name you query in Snowflake**, not a second copy of the data.

```mermaid
sequenceDiagram
    participant SP as Spark
    participant OC as Open Catalog
    participant ST as Amazon S3
    participant SF as Snowflake
    SP->>OC: Create analytics.orders using spark-writer
    SP->>ST: Write Iceberg files using vended credentials
    SP->>OC: Commit the new snapshot
    SF->>OC: Load analytics.orders using snowflake-reader
    OC-->>SF: Current metadata location
    SF->>ST: Read Iceberg files via LAKEHOUSE_EXT_VOL
```

### 3.4 Why Snowflake calls this externally managed Iceberg

The table is **externally managed from the Snowflake SQL engine's perspective** because a separate catalog controls which Iceberg metadata is current. In this scenario, that catalog is Snowflake Open Catalog. Both services are from Snowflake, but the catalog that manages `orders` is outside the account where you query `orders_oc`.

Suppose Spark adds new orders to `central_catalog.analytics.orders`:

1. **Spark writes** new data and Iceberg metadata files to S3.
2. **Spark commits** the change through Open Catalog. Once the catalog accepts the commit, its pointer references the new metadata file. This is what makes the new files part of the table; uploading files to S3 alone does not.
3. **Snowflake refreshes** its view of the table by polling Open Catalog when `AUTO_REFRESH = TRUE`. It uses the latest metadata it has refreshed to determine which files to read from S3.

The table definition in step 6 separates these responsibilities:

| Setting or object | Role |
|---|---|
| `CATALOG = 'OPEN_CATALOG_INT'` | Tells Snowflake where to look up the table's current metadata. |
| `CATALOG_TABLE_NAME = 'orders'` | Identifies the source table in the external catalog. |
| `EXTERNAL_VOLUME = 'LAKEHOUSE_EXT_VOL'` | Gives Snowflake access to the data and metadata files in S3. |
| `ICEBERG_LAB.ANALYTICS.ORDERS_OC` | Provides a local name for SQL queries, not a second copy of the table. |

**The deciding factor is which catalog accepts Iceberg commits and tracks the current metadata**, not where the files are stored or which engine writes them. In Scenario 2, the files can also live in S3, but `CATALOG = 'SNOWFLAKE'` makes Snowflake the authority. That table is **Snowflake-managed**.

---

## 4. Scenario 2: Sync Snowflake-Managed Iceberg To Open Catalog

### 4.1 Overview

In this scenario, **Snowflake creates and manages the Iceberg table**. It then publishes the table's registration and current metadata location to Snowflake Open Catalog so that an engine such as Spark or Trino can query it. Open Catalog does not take ownership of the table or receive a copy of the data.

```text
Snowflake ───── writes Iceberg files ──► S3
    │                                    ▲
    │ CATALOG_SYNC                       │ reads the same files
    ▼                                    │
Open Catalog ◄──── looks up metadata ── Spark / Trino
snowflake_publish_catalog
```

| Question | Scenario 1 | Scenario 2 |
|---|---|---|
| Who creates the source table? | Spark, connected to Open Catalog. | Snowflake, using `CREATE ICEBERG TABLE`. |
| Which catalog controls the current snapshot? | The internal `central_catalog` in Open Catalog. | Snowflake itself, through `CATALOG = 'SNOWFLAKE'`. |
| How do updates become visible to readers? | Snowflake polls Open Catalog with `AUTO_REFRESH`. | Snowflake publishes updates to Open Catalog with `CATALOG_SYNC`. |

> **Before starting:** This recipe requires an existing Snowflake Open Catalog account. For new deployments, Snowflake [recommends using Horizon Catalog](https://docs.snowflake.com/en/user-guide/tables-iceberg-open-catalog-sync) to query Snowflake-managed Iceberg tables from external engines without syncing them to a separate Open Catalog account.

### 4.2 What must exist before running the Snowflake SQL

You need:

1. A Snowflake account with a role that can create the lab objects, and a warehouse for `INSERT` and `SELECT`.
2. A dedicated S3 bucket and an IAM role that lets Snowflake **write** the table's data and metadata. The read-only `LAKEHOUSE_EXT_VOL` from Scenario 1 cannot serve as the writer volume here.
3. Access to an Open Catalog account where you can create an **external catalog** and configure separate service connections for the Snowflake publisher and external readers.

The source table `analytics_db.open_catalog.orders_publish` does **not** need to exist yet. Unlike Scenario 1, the `CREATE ICEBERG TABLE` statement in this lab creates the source table.

### 4.3 Set up publishing: from S3 to an external query

#### 1. In AWS and Snowflake: prepare writable storage

Use an S3 bucket dedicated to this lab, such as `s3://my-iceberg-publish-bucket/`, in the same AWS region as the Snowflake and Open Catalog accounts. In AWS, create `snowflake-publish-s3-rw` with permission to list the bucket and read, write, and delete objects in it. Replace the bucket and AWS account placeholders below with your values.

```sql
CREATE DATABASE IF NOT EXISTS analytics_db;
CREATE SCHEMA IF NOT EXISTS analytics_db.open_catalog;

ALTER SCHEMA analytics_db.open_catalog
  SET BASE_LOCATION_PREFIX = 'open-catalog-publish';

CREATE EXTERNAL VOLUME publish_ext_vol
  STORAGE_LOCATIONS = ((
    NAME = 'publish_s3'
    STORAGE_PROVIDER = 'S3'
    STORAGE_BASE_URL = 's3://my-iceberg-publish-bucket/'
    STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::<aws-account-id>:role/snowflake-publish-s3-rw'
  ))
  ALLOW_WRITES = TRUE;

DESC EXTERNAL VOLUME publish_ext_vol;
```

Copy `STORAGE_AWS_IAM_USER_ARN` and `STORAGE_AWS_EXTERNAL_ID` from the `DESC` output. In the AWS trust policy for `snowflake-publish-s3-rw`, allow that IAM user to call `sts:AssumeRole` with `sts:ExternalId` set to the copied value. Check the writable volume after updating the trust policy:

```sql
SELECT SYSTEM$VERIFY_EXTERNAL_VOLUME('PUBLISH_EXT_VOL');
```

Keep the two storage settings distinct:

| Setting | Value |
|---|---|
| `STORAGE_BASE_URL` on the Snowflake external volume | `s3://my-iceberg-publish-bucket/` |
| Default base location in Open Catalog | `s3://my-iceberg-publish-bucket/open-catalog-publish/` |

Do not include `BASE_LOCATION_PREFIX` in `STORAGE_BASE_URL`. In this lab, omit `BASE_LOCATION` from `CREATE ICEBERG TABLE` so Snowflake creates a separate directory for each table under the configured prefix. Keep table locations non-overlapping, especially when using credential vending. See [Configure an external volume for Amazon S3](https://docs.snowflake.com/en/user-guide/tables-iceberg-configure-external-volume-s3).

#### 2. In Open Catalog: create the external destination and service connections

In the **Open Catalog account**, go to **Catalogs → + Create**:

| Field | Value |
|---|---|
| Name | `snowflake_publish_catalog` |
| External | **On**. Snowflake, not Open Catalog, manages the source table. |
| Storage Provider | `S3` |
| Default base location | `s3://my-iceberg-publish-bucket/open-catalog-publish/` |
| S3 role ARN | The ARN of a separate IAM role that gives Open Catalog read and list access to the published files. |

Use the **IAM user ARN** and **External ID** from the new catalog's **Storage Details** to update that role's trust policy. Do not reuse the IAM identity from `DESC EXTERNAL VOLUME`: that identity belongs to the Snowflake account that writes the files. If Spark will use temporary storage credentials issued by Open Catalog, [enable credential vending](https://docs.snowflake.com/en/user-guide/opencatalog/enable-credential-vending-external-catalog). It is off by default for external catalogs.

Under **Connections → + Connection**, create separate service connections and assign their catalog roles:

| Connection | Principal role | Catalog permissions |
|---|---|---|
| `snowflake-publisher` | `sf_publisher` | `TABLE_CREATE`, `TABLE_WRITE_PROPERTIES`, `TABLE_DROP`, `NAMESPACE_CREATE`, and `NAMESPACE_DROP`. These let Snowflake synchronize registrations and namespaces. |
| `spark-publish-reader` | `spark_publish_reader` | Catalog and namespace discovery, table property reads, and table data reads. Do not grant write access. |

In the catalog's **Roles** tab, grant each catalog role to the corresponding principal role. Save each connection's Client ID and Client Secret in a secrets manager. See [Configure Open Catalog resources for sync](https://docs.snowflake.com/en/user-guide/tables-iceberg-open-catalog-sync#step-3-configure-open-catalog-resources).

#### 3. In Snowflake: configure the integration and enable sync

Use the credentials from **`snowflake-publisher`**, not the Spark reader:

```sql
CREATE CATALOG INTEGRATION my_open_catalog_int
  CATALOG_SOURCE = POLARIS
  TABLE_FORMAT = ICEBERG
  REST_CONFIG = (
    CATALOG_URI = 'https://<org>-<open-catalog-account>.snowflakecomputing.com/polaris/api/catalog'
    CATALOG_NAME = 'snowflake_publish_catalog'
  )
  REST_AUTHENTICATION = (
    TYPE = OAUTH
    OAUTH_CLIENT_ID = '<snowflake-publisher-client-id>'
    OAUTH_CLIENT_SECRET = '<snowflake-publisher-client-secret>'
    OAUTH_ALLOWED_SCOPES = ('PRINCIPAL_ROLE:sf_publisher')
  )
  ENABLED = TRUE;
```

The integration only configures the destination and connection. To start syncing eligible tables, set `CATALOG_SYNC`. Scope the lab to one schema:

```sql
ALTER SCHEMA analytics_db.open_catalog
  SET CATALOG_SYNC = 'MY_OPEN_CATALOG_INT';
```

Use `ALTER DATABASE analytics_db SET CATALOG_SYNC = 'MY_OPEN_CATALOG_INT'` instead if you intend to publish qualifying Snowflake-managed Iceberg tables across the database. Unlike Scenario 1, there is no need to specify `CATALOG_NAMESPACE` in the integration. By default, Snowflake publishes the database and schema as two parent namespaces in Open Catalog.

#### 4. In Snowflake: create and populate the source Iceberg table

```sql
CREATE ICEBERG TABLE analytics_db.open_catalog.orders_publish (
  order_id NUMBER,
  order_date DATE,
  net_amount NUMBER(18,2)
)
CATALOG = 'SNOWFLAKE'
EXTERNAL_VOLUME = 'PUBLISH_EXT_VOL';

INSERT INTO analytics_db.open_catalog.orders_publish VALUES
  (101, DATE '2026-01-10', 50.00),
  (102, DATE '2026-01-10', 30.00),
  (103, DATE '2026-01-11', 80.00);
```

This time you define the columns because **Snowflake creates the source Iceberg table**. The `INSERT` writes Iceberg files in S3 and commits the snapshot through Snowflake's own catalog. `CATALOG_SYNC` then publishes the updated table metadata. There is no `AUTO_REFRESH = TRUE` in this table definition: Snowflake is sending updates, not polling Open Catalog for them.

#### 5. Verify the table, the sync configuration, and the external query

First, verify the source table in Snowflake:

```sql
SHOW ICEBERG TABLES IN SCHEMA analytics_db.open_catalog;

SELECT order_date, COUNT(*) AS orders_cnt, SUM(net_amount) AS net_total
FROM analytics_db.open_catalog.orders_publish
GROUP BY order_date
ORDER BY order_date;
```

The `SHOW` output should list `SNOWFLAKE` as the `catalog_name` and `MY_OPEN_CATALOG_INT` as the `catalog_sync_name`. This confirms the configured catalog and destination, not that an external reader has seen the latest snapshot. The expected query result is:

| ORDER_DATE | ORDERS_CNT | NET_TOTAL |
|---|---:|---:|
| 2026-01-10 | 2 | 80.00 |
| 2026-01-11 | 1 | 80.00 |

Next, look for `snowflake_publish_catalog.analytics_db.open_catalog.orders_publish` in Open Catalog. This is the logical catalog/namespace/table path with the default nested namespace mapping.

To verify the read path, reuse the [Spark REST catalog setup from Scenario 1](#4-in-spark-create-the-source-iceberg-table-orders). Change the Spark alias from `oc` to `publish`, set its `warehouse` to `snowflake_publish_catalog`, and use the `spark-publish-reader` credentials with scope `PRINCIPAL_ROLE:spark_publish_reader`. If you enabled credential vending in step 2, keep the `vended-credentials` header. Otherwise configure the Spark runtime with its own read-only access to the published S3 files.

Run the same aggregation in Spark SQL, using the exact namespace, table, and column names exposed to the reader:

```sql
SELECT order_date, COUNT(*) AS orders_cnt, SUM(net_amount) AS net_total
FROM publish.analytics_db.open_catalog.orders_publish
GROUP BY order_date
ORDER BY order_date;
```

The results should match once sync completes. If the table is listed but Spark cannot read it, verify the reader's catalog privileges and S3 access. If the table is missing or stale, check the sync destination, publisher privileges, and allowed storage locations. To send an update for this table and inspect the response, use [`SYSTEM$SEND_NOTIFICATIONS_TO_CATALOG`](https://docs.snowflake.com/en/sql-reference/functions/system_send_notifications_to_catalog):

```sql
SELECT SYSTEM$SEND_NOTIFICATIONS_TO_CATALOG(
  'TABLE',
  'ANALYTICS_DB.OPEN_CATALOG.ORDERS_PUBLISH',
  'UPDATE',
  'MY_OPEN_CATALOG_INT'
);
```

```mermaid
sequenceDiagram
    participant ENG as Data engineer
    participant SF as Snowflake
    participant ST as External volume storage
    participant OC as Open Catalog
    participant RE as Spark or Trino
    ENG->>SF: ALTER SCHEMA analytics_db.open_catalog SET CATALOG_SYNC
    ENG->>SF: CREATE ICEBERG TABLE orders_publish (CATALOG = SNOWFLAKE)
    SF->>ST: Write data and metadata under the base location prefix
    SF->>OC: Sync table registration and metadata location
    ENG->>SF: INSERT new rows
    SF->>ST: Write new snapshot files
    SF->>OC: Sync new metadata location
    RE->>OC: Load table orders_publish
    OC-->>RE: Current metadata location, table is read-only
    RE->>ST: Read the same data files
```

### 4.4 Why this remains Snowflake-managed Iceberg

| Setting | What it controls |
|---|---|
| `CATALOG = 'SNOWFLAKE'` | **Who manages the table.** Snowflake coordinates commits and determines the current snapshot. |
| `EXTERNAL_VOLUME = 'PUBLISH_EXT_VOL'` | **Where the files are stored and how Snowflake accesses them.** Here they are in S3. |
| `CATALOG_SYNC = 'MY_OPEN_CATALOG_INT'` | **Where the table state is published.** The integration points to `snowflake_publish_catalog`. |

`CATALOG = 'SNOWFLAKE'` does not mean the files must be stored inside Snowflake. [Snowflake Storage](https://docs.snowflake.com/en/user-guide/tables-iceberg-internal-storage) is a separate choice made with `EXTERNAL_VOLUME = 'SNOWFLAKE_MANAGED'`. This lab uses a customer-owned S3 bucket so the external reader can access the published files there.

**Snowflake remains the writer in this workflow.** Spark and Trino read the published table; they do not commit changes through the external catalog. External readers can lag behind Snowflake until sync completes.

---

## 5. Scenario 3: Service Principals And RBAC

Open Catalog is easier to understand if you design principals by workload, not by human team names.

Recommended pattern:

- one service principal for Spark ETL
- one service principal for Trino BI
- one service principal for Snowflake read path
- one service principal for Flink ingestion if applicable

Good access model:

- catalog roles define object privileges
- principal roles group those privileges per workload
- service principals inherit exactly one workload-oriented principal role

Architectural reason:

- this keeps control-plane ownership explicit
- it scales better than ad hoc per-engine manual permissions

Example mental mapping:

- `spark_etl_principal` -> `spark_etl_role` -> write/read catalog roles
- `trino_bi_principal` -> `trino_bi_role` -> read-only catalog roles
- `snowflake_pipeline_principal` -> `snowflake_pipeline_role` -> namespace/table access required for Snowflake integrations

```mermaid
flowchart LR
    SPK["spark_etl_principal"] --> SPR["spark_etl_role"] --> W["write and read catalog roles"]
    TRP["trino_bi_principal"] --> TRR["trino_bi_role"] --> R["read-only catalog roles"]
    SFP["snowflake_pipeline_principal"] --> SFR["snowflake_pipeline_role"] --> N["namespace and table access for Snowflake integrations"]
```

One lane per workload makes reviews simple: to audit what Trino can do, read one lane.

---

## 6. Scenario 4: Credential Vending And Path Safety

Credential vending is useful because Open Catalog can vend temporary storage access to engines.

But do not enable it casually for badly organized storage.

Bad path pattern:

- `/catalog/schema/table1`
- `/catalog/schema/table1/table2`

This is dangerous because access to `table1` can also expose `table2` storage.

Good path pattern:

- `/catalog/schema/table1`
- `/catalog/schema/table2`

Rule:

- one table, one directory root
- directory hierarchy should mirror namespace hierarchy

This is not just neatness.

It is part of the access-control model.

```mermaid
flowchart LR
    subgraph BAD["Bad: nested table directories"]
        B1["/catalog/schema/table1"] --> B2["/catalog/schema/table1/table2"]
        BC["Credential for table1"] -.->|"also reaches"| B2
    end
    subgraph GOOD["Good: one table, one root"]
        G0["/catalog/schema"] --> G1["/catalog/schema/table1"]
        G0 --> G2["/catalog/schema/table2"]
        GC["Credential for table1"] -.->|"only reaches"| G1
    end
```

A vended credential covers a path prefix, so nesting one table inside another turns a single grant into two.

---

## 7. Scenario 5: Open Catalog Versus Horizon Catalog

Use Open Catalog when:

- you want a shared REST-catalog control plane
- multiple engines should meet at a neutral catalog layer
- Snowflake should either consume Open Catalog tables or publish through sync

Use Horizon Catalog when:

- the real goal is simpler external-engine access to Snowflake-managed Iceberg tables
- Snowflake should stay the metadata authority
- you want to reuse Snowflake users, roles, policies, and authentication directly

Strong comparison rule:

- Open Catalog = catalog governance product
- Horizon Catalog = Snowflake-native external-engine access path for Snowflake-managed Iceberg

If the question is “how do Spark or Trino read my Snowflake-managed Iceberg tables?”

you should compare Horizon Catalog first against Open Catalog sync.

If the question is “which catalog authority should all engines share?”

you should compare Open Catalog against Glue or Unity-style catalogs instead.

---

## 8. Scenario 6: Engine Onboarding Decision

When a new engine arrives, decide using this sequence:

1. Is Snowflake the metadata authority or only one participant?
2. Does the engine need read only or read/write?
3. Should the engine authenticate against Snowflake identities or Open Catalog service principals?
4. Is the workload better served by Open Catalog RBAC or existing Snowflake roles and policies?
5. Is storage layout clean enough for credential vending?

This prevents random tool-driven architecture.

---

## 9. Practical Anti-Patterns

### Anti-pattern 1: Treating Open Catalog as a synonym for Iceberg interoperability

Wrong mindset:

- "We need Iceberg, so we need Open Catalog."

Correct mindset:

- Open Catalog is one catalog-layer option, not the definition of interoperability itself

### Anti-pattern 2: Using Open Catalog when Horizon is enough

Wrong mindset:

- "Any external-engine access means we need a separate catalog product."

Correct mindset:

- if Snowflake-managed Iceberg access through Snowflake is enough, Horizon may be the simpler answer

### Anti-pattern 3: Ignoring namespace and path discipline

Wrong mindset:

- "We'll clean storage layout later."

Correct mindset:

- layout and namespace shape are part of security and future operability from day one

---

## 10. Short Summary

Open Catalog becomes practical when you can operate these boundaries clearly:

- who owns metadata authority
- which engines connect through service principals
- which paths are query versus sync
- whether Horizon is enough for the use case
- whether storage layout is safe for credential vending

That is the difference between “knowing the feature exists” and actually designing a working multi-engine control plane.