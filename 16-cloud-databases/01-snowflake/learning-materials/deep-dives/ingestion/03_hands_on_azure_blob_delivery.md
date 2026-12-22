# Hands-on: Publish and Verify a Delivery in Azure Blob Storage

## 1. What you will build

This lab takes a small, Kafka-shaped export through **local preparation → Azure Blob upload → independent read and verification**. You will publish three immutable gzip JSON Lines files and a manifest, then verify the stored bytes using a separate reader identity.

The data is synthetic. Each file represents one Kafka partition and ten consecutive offsets, so the expected delivery scope is independently known: three partitions, offsets `[0, 10)` in each, and 30 order records in total. This is a storage-delivery lab, not a Kafka cluster lab: the fixture simulates already-finalized Kafka sink output.

```mermaid
flowchart LR
    FIX[Deterministic orders fixture<br/>3 partitions x 10 records] --> PUB[Publisher identity]
    PUB -->|finalized data files first| DATA[(Private Blob container<br/>landing prefix)]
    PUB -->|manifest last| CTRL[(control prefix)]
    DATA --> VER[Verifier<br/>reader identity]
    CTRL --> VER
    VER -->|VERIFIED or specific failure| RESULT[Local lab result]
    DATA -. later, separate lesson .-> SF[Snowflake stage / COPY / Snowpipe]
```

**Important:** `VERIFIED` is a status this lab's verifier prints. Azure Blob Storage does not create it, and Snowpipe does not wait for it. In a real pipeline, persist the verifier result in a durable delivery ledger or orchestration state store, keyed by feed and batch ID.

### Learning outcomes

By the end, you can:

- explain the difference between an acknowledged object write, a complete delivery, and a verified delivery;
- create a private test boundary and assign separate publisher and verifier identities;
- generate reproducible compressed data and a manifest with exact byte counts, SHA-256 checksums, record counts, and Kafka offset ranges;
- publish data objects first and the manifest last;
- verify the published objects by reading them back as the reader, not as an administrator;
- distinguish a missing object, denied read, byte mismatch, invalid JSON, and incomplete source range;
- explain why Snowpipe can load finalized files before the whole batch is complete.

## 2. Scope, cost, and prerequisites

### Scope

The lab ends at **verified files in Blob Storage**. It does not create a Kafka cluster, Snowflake account, external stage, Event Grid subscription, pipe, or `COPY INTO` target. No Snowflake load is implied by a `VERIFIED` result.

The base path uses Azure Blob Storage with Microsoft Entra ID and the `az` CLI. Other providers remain in the companion [object storage guide](01_files_in_object_storage.md). Azure CLI upload/download calls are executed by a Python standard-library program; there are no Python package dependencies.

### Cost and safety

- Prefer a dedicated lab storage account and container. If using an existing account, use a dedicated private container and a unique run prefix.
- The sample is tiny, but storage requests and the storage account can incur charges. Review the account's region, redundancy, network, retention, and pricing before creating resources.
- Do not use a container already connected to an active Snowpipe or other consumer. Snowpipe could load each finalized file before verification.
- The built-in `Storage Blob Data Contributor` role includes delete permissions. For this isolated lab, assign it only to the publisher on the dedicated container. For production, use a reviewed custom role or an isolation design that removes delete access.
- Use test data only. Do not put credentials, real orders, or personal information in files, object names, logs, or manifests.
- Keep Shared Key access and anonymous/public blob access disabled where policy permits. Do not paste account keys, SAS tokens, or access tokens into commands or files.

### Required tools and identities

- Python 3.10 or newer
- Azure CLI (`az`)
- A Microsoft Entra identity able to sign in to Azure CLI
- A **publisher identity** with blob write permission on the lab container
- A separate **verifier identity** with blob read permission on the lab container
- A cloud administrator to create the container and assign roles, if you do not already have the setup

For a local interactive lab, these can be two dedicated test users. In an automated pipeline, prefer separate workload identities or federated credentials over saved user passwords. A single identity holding both roles can run the code but **cannot demonstrate role separation**.

## 3. Define the delivery contract

The batch ID is `orders-0042`. Each partition contains ten records with offsets 0 through 9; `next_offset=10` is exclusive.

| Partition | Expected offsets | Expected records | File |
| --- | --- | ---: | --- |
| 0 | `[0, 10)` | 10 | `data/partition=0/offsets=000000000000-000000000009.jsonl.gz` |
| 1 | `[0, 10)` | 10 | `data/partition=1/offsets=000000000000-000000000009.jsonl.gz` |
| 2 | `[0, 10)` | 10 | `data/partition=2/offsets=000000000000-000000000009.jsonl.gz` |

This fixture intentionally uses contiguous offsets. Real Kafka offsets can have gaps from filtering, compaction, or other source behavior. A production contract must define whether its ranges mean “consumer position advanced through this boundary” or “one emitted event exists at every numeric offset.” Do not assume those statements are interchangeable.

The local manifest is a **candidate publication record**, not yet proof of delivery. The verifier compares its claims with independent lab expectations and then fetches the actual cloud bytes. In a production system, expected partitions/ranges should come from the producer's durable source progress or an agreed delivery ledger—not merely be copied from the manifest being checked.

The object layout separates data and control records:

```text
<run-prefix>/landing/orders/batch_id=orders-0042/data/partition=0/offsets=....jsonl.gz
<run-prefix>/landing/orders/batch_id=orders-0042/data/partition=1/offsets=....jsonl.gz
<run-prefix>/landing/orders/batch_id=orders-0042/data/partition=2/offsets=....jsonl.gz
<run-prefix>/control/orders/batch_id=orders-0042/_manifest.json
```

Configure any future storage event subscription or Snowpipe file-discovery path to select the data prefix only. A manifest is a control object, not a data file.

## 4. Prepare Azure access

### 4.1 Select or create an isolated destination

The resource owner supplies:

```bash
export AZURE_TENANT_ID="<tenant-id>"
export AZURE_SUBSCRIPTION_ID="<subscription-id>"
export AZURE_RESOURCE_GROUP="<resource-group>"
export AZURE_STORAGE_ACCOUNT="<globally-unique-storage-account-name>"
export AZURE_CONTAINER="<dedicated-private-container>"
export LAB_RUN_ID="orders-lab-20261222-a1b2"
```

Replace every placeholder. `LAB_RUN_ID` must be unique to your run; use that same value in both data and control prefixes. Keep the resource group and account scope explicit: the commands below must not be pointed at a production account/container.

An administrator provisions a storage account/container according to the organization's policy. If creating a lab account, choose the region and redundancy intentionally and enforce HTTPS, the organization's minimum TLS version, and disabled public blob access. Do not enable anonymous access to make the exercise easier.

For an already provisioned private account, the administrator can create the container and assign data-plane roles as follows:

```bash
az login --tenant "$AZURE_TENANT_ID"
az account set --subscription "$AZURE_SUBSCRIPTION_ID"
az account show --query '{subscription:id,tenant:tenantId,user:user.name}' --output table

# Run this provisioning section as an authorized administrator.
az storage container create \
  --account-name "$AZURE_STORAGE_ACCOUNT" \
  --name "$AZURE_CONTAINER" \
  --auth-mode login \
  --public-access off

ACCOUNT_RESOURCE_ID="$(az storage account show \
  --resource-group "$AZURE_RESOURCE_GROUP" \
  --name "$AZURE_STORAGE_ACCOUNT" \
  --query id --output tsv)"
CONTAINER_SCOPE="${ACCOUNT_RESOURCE_ID}/blobServices/default/containers/${AZURE_CONTAINER}"
printf 'Container RBAC scope: %s\n' "$CONTAINER_SCOPE"
```

The administrator needs the control-plane permissions to inspect the account and create the container. `--auth-mode login` uses Microsoft Entra authorization for the blob operation. Depending on the administrator's setup, they may need an appropriate blob data role to create the container.

### 4.2 Grant separate data-plane roles

Obtain the object IDs for the **publisher** and **verifier** principals from the organization's identity administrator. Assign roles at the lab container scope:

```bash
export PUBLISHER_OBJECT_ID="<publisher-principal-object-id>"
export VERIFIER_OBJECT_ID="<verifier-principal-object-id>"

az role assignment create \
  --assignee-object-id "$PUBLISHER_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Contributor" \
  --scope "$CONTAINER_SCOPE"

az role assignment create \
  --assignee-object-id "$VERIFIER_OBJECT_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Reader" \
  --scope "$CONTAINER_SCOPE"
```

If your principals are users rather than service principals, set `--assignee-principal-type User`. Role changes can take time to propagate. Do not broaden the scope to the subscription to work around a propagation delay.

| Principal | Lab role | Expected behavior |
| --- | --- | --- |
| Publisher | `Storage Blob Data Contributor` on the dedicated lab container | Can upload the three data files and the manifest. This built-in role can also delete blobs, so do not reuse it for a production writer that must be unable to delete. |
| Verifier | `Storage Blob Data Reader` on the dedicated lab container | Can read the control manifest and data objects; cannot upload or delete them. |
| Administrator | Container provisioning and role-assignment rights | Used for setup and cleanup, not for the verification test. |

These are Azure **Blob data-plane** permissions. A management-plane `Owner`/`Contributor` assignment alone is not the same as permission to read or write blob data. Keep role assignment and actual data access as separate checks.

Sign in as the publisher and verify the principal before uploading:

```bash
az login --tenant "$AZURE_TENANT_ID"
az account set --subscription "$AZURE_SUBSCRIPTION_ID"
az account show --query '{tenant:tenantId,user:user.name}' --output table
```

When ready to verify, sign out and sign in as the reader. Confirm the identity again. Do not claim least-privilege verification if the same administrator identity performs both phases.

## 5. Create the local program

Create a clean workspace and save the following complete program as `orders_lab.py`:

```python
import argparse
import gzip
import hashlib
import io
import json
import subprocess
import tempfile
import zlib
from pathlib import Path

BATCH_ID = "orders-0042"
FEED = "orders"
TOPIC = "orders"
PARTITIONS = range(3)
FIRST_OFFSET = 0
NEXT_OFFSET = 10
EXPECTED_RECORDS = 30


def expected_key(partition):
    return (
        f"data/partition={partition}/"
        f"offsets={FIRST_OFFSET:012d}-{NEXT_OFFSET - 1:012d}.jsonl.gz"
    )


def expected_source_scope():
    return {
        "topic": TOPIC,
        "partitions": [
            {
                "partition": partition,
                "first_offset": FIRST_OFFSET,
                "next_offset": NEXT_OFFSET,
            }
            for partition in PARTITIONS
        ],
    }


def encode_records(records):
    raw = io.BytesIO()
    with gzip.GzipFile(filename="", mode="wb", fileobj=raw, mtime=0) as stream:
        with io.TextIOWrapper(stream, encoding="utf-8", newline="\n") as text:
            for record in records:
                text.write(json.dumps(record, separators=(",", ":")) + "\n")
    return raw.getvalue()


def make_record(partition, offset):
    return {
        "order_id": f"O-{partition}-{offset:04d}",
        "amount_cents": 1000 + partition * 100 + offset,
        "source_topic": TOPIC,
        "source_partition": partition,
        "source_offset": offset,
        "event_time": "2026-12-22T09:00:00Z",
    }


def make_batch(workdir):
    root = workdir / BATCH_ID
    root.mkdir(parents=True, exist_ok=False)
    files = []
    for partition in PARTITIONS:
        records = [
            make_record(partition, offset)
            for offset in range(FIRST_OFFSET, NEXT_OFFSET)
        ]
        key = expected_key(partition)
        path = root / key
        path.parent.mkdir(parents=True, exist_ok=True)
        payload = encode_records(records)
        path.write_bytes(payload)
        files.append(
            {
                "key": key,
                "partition": partition,
                "first_offset": FIRST_OFFSET,
                "next_offset": NEXT_OFFSET,
                "records": len(records),
                "bytes": len(payload),
                "sha256": hashlib.sha256(payload).hexdigest(),
            }
        )

    manifest = {
        "contract_version": 1,
        "feed": FEED,
        "batch_id": BATCH_ID,
        "status": "complete",
        "source_scope": expected_source_scope(),
        "files": files,
        "total_records": sum(item["records"] for item in files),
    }
    (root / "_manifest.json").write_text(
        json.dumps(manifest, indent=2) + "\n",
        encoding="utf-8",
    )
    return root


def load_manifest(path):
    with path.open(encoding="utf-8") as stream:
        return json.load(stream)


def parse_payload(payload, key):
    try:
        raw = gzip.decompress(payload)
        text = raw.decode("utf-8")
    except (OSError, EOFError, UnicodeDecodeError, zlib.error) as exc:
        raise ValueError(f"{key}: invalid gzip or UTF-8 payload: {exc}") from exc

    lines = text.splitlines()
    records = []
    for number, line in enumerate(lines, start=1):
        try:
            record = json.loads(line, parse_constant=reject_json_constant)
        except (json.JSONDecodeError, ValueError) as exc:
            raise ValueError(f"{key}: invalid JSON at line {number}: {exc}") from exc
        if not isinstance(record, dict):
            raise ValueError(f"{key}: expected an object at line {number}")
        records.append(record)
    return records


def reject_json_constant(value):
    raise ValueError(f"invalid JSON constant {value}")


def verify_delivery(manifest, fetch_bytes):
    if (
        manifest.get("contract_version") != 1
        or manifest.get("feed") != FEED
        or manifest.get("batch_id") != BATCH_ID
        or manifest.get("status") != "complete"
    ):
        raise ValueError("unexpected feed, batch, contract version, or status")
    if manifest.get("source_scope") != expected_source_scope():
        raise ValueError("Kafka source partition/offset scope is incomplete or unexpected")

    expected_keys = {expected_key(partition) for partition in PARTITIONS}
    entries = manifest.get("files")
    if not isinstance(entries, list):
        raise ValueError("manifest files must be a list")
    keys = [entry.get("key") for entry in entries]
    if len(keys) != len(set(keys)):
        raise ValueError("manifest contains duplicate keys")
    if set(keys) != expected_keys:
        missing = sorted(expected_keys - set(keys))
        unexpected = sorted(set(keys) - expected_keys)
        raise ValueError(f"file set mismatch: missing={missing}, unexpected={unexpected}")
    if manifest.get("total_records") != EXPECTED_RECORDS:
        raise ValueError("manifest total differs from the independent expected total")

    observed_ids = set()
    observed_records = 0
    for entry in entries:
        partition = entry.get("partition")
        if partition not in PARTITIONS:
            raise ValueError(f"{entry['key']}: unexpected partition")
        if (
            entry.get("first_offset") != FIRST_OFFSET
            or entry.get("next_offset") != NEXT_OFFSET
            or entry.get("records") != NEXT_OFFSET - FIRST_OFFSET
        ):
            raise ValueError(f"{entry['key']}: declared offset range/count mismatch")

        payload = fetch_bytes(entry["key"])
        if payload is None:
            raise FileNotFoundError(f"object not found: {entry['key']}")
        if len(payload) != entry.get("bytes"):
            raise ValueError(f"{entry['key']}: byte count mismatch")
        if hashlib.sha256(payload).hexdigest() != entry.get("sha256"):
            raise ValueError(f"{entry['key']}: SHA-256 mismatch")

        records = parse_payload(payload, entry["key"])
        expected_records = [
            make_record(partition, offset)
            for offset in range(FIRST_OFFSET, NEXT_OFFSET)
        ]
        if records != expected_records:
            raise ValueError(f"{entry['key']}: records do not match the source range")
        for record in records:
            order_id = record["order_id"]
            if order_id in observed_ids:
                raise ValueError(f"duplicate order_id in batch: {order_id}")
            observed_ids.add(order_id)
        observed_records += len(records)

    if observed_records != EXPECTED_RECORDS:
        raise ValueError(
            f"observed {observed_records} records; expected {EXPECTED_RECORDS}"
        )
    return observed_records


def run_az(arguments):
    result = subprocess.run(
        ["az", *arguments],
        check=False,
        capture_output=True,
        text=True,
    )
    if result.returncode:
        detail = result.stderr.strip() or result.stdout.strip()
        raise RuntimeError(
            f"Azure CLI command failed (exit {result.returncode}): {detail}"
        )


def blob_name(prefix, relative_key):
    clean_prefix = prefix.strip("/")
    if not clean_prefix or any(part in {".", ".."} for part in clean_prefix.split("/")):
        raise ValueError("use a non-empty, normalized blob prefix")
    if relative_key.startswith("/") or ".." in relative_key.split("/"):
        raise ValueError(f"unsafe manifest key: {relative_key}")
    return f"{clean_prefix}/{BATCH_ID}/{relative_key}"


def manifest_blob_name(prefix):
    clean_prefix = prefix.strip("/")
    if not clean_prefix or any(part in {".", ".."} for part in clean_prefix.split("/")):
        raise ValueError("use a non-empty, normalized control prefix")
    return f"{clean_prefix}/{BATCH_ID}/_manifest.json"


def upload_blob(account, container, name, local_path):
    run_az(
        [
            "storage", "blob", "upload",
            "--auth-mode", "login",
            "--account-name", account,
            "--container-name", container,
            "--name", name,
            "--file", str(local_path),
            "--if-none-match", "*",
            "--only-show-errors",
        ]
    )


def download_blob(account, container, name, local_path):
    local_path.parent.mkdir(parents=True, exist_ok=True)
    run_az(
        [
            "storage", "blob", "download",
            "--auth-mode", "login",
            "--account-name", account,
            "--container-name", container,
            "--name", name,
            "--file", str(local_path),
            "--only-show-errors",
        ]
    )
    return local_path.read_bytes()


def verify_local(workdir):
    root = workdir / BATCH_ID
    manifest = load_manifest(root / "_manifest.json")

    def fetch(key):
        try:
            return (root / key).read_bytes()
        except FileNotFoundError:
            return None

    count = verify_delivery(manifest, fetch)
    print(f"VERIFIED {BATCH_ID}: 3 files, {count} records")


def publish(workdir, account, container, data_prefix, control_prefix):
    root = workdir / BATCH_ID
    manifest = load_manifest(root / "_manifest.json")
    verify_delivery(manifest, lambda key: (root / key).read_bytes())

    # The successful upload response confirms each object write. It does not
    # prove the whole source batch; that scope is checked by the manifest contract.
    for entry in manifest["files"]:
        upload_blob(
            account,
            container,
            blob_name(data_prefix, entry["key"]),
            root / entry["key"],
        )

    # Publish the control record only after all data uploads returned success.
    upload_blob(
        account,
        container,
        manifest_blob_name(control_prefix),
        root / "_manifest.json",
    )
    print(f"PUBLISHED {BATCH_ID}: 3 data files, manifest last")


def verify_cloud(workdir, account, container, data_prefix, control_prefix):
    with tempfile.TemporaryDirectory(prefix="orders-blob-verify-") as temporary:
        root = Path(temporary)
        manifest_path = root / "_manifest.json"
        download_blob(
            account,
            container,
            manifest_blob_name(control_prefix),
            manifest_path,
        )
        manifest = load_manifest(manifest_path)

        def fetch(key):
            local_path = root / key
            return download_blob(
                account,
                container,
                blob_name(data_prefix, key),
                local_path,
            )

        count = verify_delivery(manifest, fetch)
        print(f"VERIFIED {BATCH_ID}: 3 cloud files, {count} records")


def expect_failure(label, expected_error, operation):
    try:
        operation()
    except expected_error as error:
        print(f"PASS failure drill: {label}: {error}")
    else:
        raise AssertionError(f"failure drill unexpectedly passed: {label}")


def self_test(workdir):
    root = workdir / BATCH_ID
    manifest = load_manifest(root / "_manifest.json")
    payloads = {
        entry["key"]: (root / entry["key"]).read_bytes()
        for entry in manifest["files"]
    }

    def verify(test_manifest, fetch):
        return verify_delivery(test_manifest, fetch)

    expect_failure(
        "manifest omits a required partition",
        ValueError,
        lambda: verify({**manifest, "files": manifest["files"][:-1]}, payloads.get),
    )
    missing_key = expected_key(2)
    expect_failure(
        "declared object is absent",
        FileNotFoundError,
        lambda: verify(manifest, lambda key: None if key == missing_key else payloads[key]),
    )

    corrupt = dict(payloads)
    key = expected_key(2)
    corrupt[key] = corrupt[key][:-1] + bytes([corrupt[key][-1] ^ 1])
    expect_failure(
        "object bytes changed",
        ValueError,
        lambda: verify(manifest, corrupt.get),
    )

    invalid_json = dict(payloads)
    lines = gzip.decompress(invalid_json[key]).splitlines(keepends=True)
    raw = io.BytesIO()
    with gzip.GzipFile(filename="", mode="wb", fileobj=raw, mtime=0) as stream:
        stream.write(b'{"order_id":"bad"}\n')
        stream.write(b'{"order_id": NaN}\n')
        stream.writelines(lines[2:])
    invalid_json[key] = raw.getvalue()
    changed_manifest = json.loads(json.dumps(manifest))
    changed_entry = next(item for item in changed_manifest["files"] if item["key"] == key)
    changed_entry["bytes"] = len(invalid_json[key])
    changed_entry["sha256"] = hashlib.sha256(invalid_json[key]).hexdigest()
    expect_failure(
        "checksum matches but JSON is invalid",
        ValueError,
        lambda: verify(changed_manifest, invalid_json.get),
    )

    expect_failure(
        "reader is denied",
        PermissionError,
        lambda: verify(
            manifest,
            lambda key: (_ for _ in ()).throw(PermissionError("403 Forbidden")),
        ),
    )


def add_cloud_arguments(parser):
    parser.add_argument("--account", required=True)
    parser.add_argument("--container", required=True)
    parser.add_argument("--data-prefix", required=True)
    parser.add_argument("--control-prefix", required=True)


def main():
    parser = argparse.ArgumentParser(description="Azure Blob delivery verification lab")
    parser.add_argument("--workdir", type=Path, default=Path("lab-work"))
    commands = parser.add_subparsers(dest="command", required=True)
    commands.add_parser("build", help="create the deterministic local batch")
    commands.add_parser("verify-local", help="verify the local candidate delivery")
    commands.add_parser("self-test", help="run local failure drills")
    publish_parser = commands.add_parser("publish", help="upload data, then manifest")
    add_cloud_arguments(publish_parser)
    verify_parser = commands.add_parser("verify-cloud", help="read back and verify as reader")
    add_cloud_arguments(verify_parser)
    args = parser.parse_args()

    if args.command == "build":
        root = make_batch(args.workdir)
        print(f"BUILT {root}: 3 files, {EXPECTED_RECORDS} records")
    elif args.command == "verify-local":
        verify_local(args.workdir)
    elif args.command == "self-test":
        self_test(args.workdir)
    elif args.command == "publish":
        publish(
            args.workdir,
            args.account,
            args.container,
            args.data_prefix,
            args.control_prefix,
        )
    elif args.command == "verify-cloud":
        verify_cloud(
            args.workdir,
            args.account,
            args.container,
            args.data_prefix,
            args.control_prefix,
        )


if __name__ == "__main__":
    main()
```

### What the code proves—and what it does not

- `encode_records` writes deterministic gzip bytes. SHA-256 covers the **compressed bytes** that are uploaded.
- `source_scope` declares partition ranges; the verifier compares them with independent lab expectations.
- The verifier checks exact keys, offsets, record identities, byte counts, checksums, gzip decoding, JSON parsing, and duplicate `order_id` values.
- `publish` uploads all data keys before it uploads the manifest. `--if-none-match '*'` requests create-only behavior; a conflicting existing object must fail rather than be silently overwritten.
- `verify-cloud` downloads the manifest and each declared data object as the currently signed-in principal. It does not fall back to local bytes or turn a permission error into “file missing.”
- This lab's fixed 30-record contract is intentionally simple. A real source must expose an independently trustworthy export-complete signal or source-progress boundary.
- A CLI timeout is an **ambiguous outcome**. This program fails visibly; it does not blindly retry. Reconcile the exact object with the reader identity and compare it with the local manifest before deciding how to continue.

## 6. Run the account-free part first

Run from a clean workspace:

```bash
mkdir -p object-storage-lab
cd object-storage-lab
python3 --version
az version
```

Save the code above as `orders_lab.py`, then create and check the batch:

```bash
python3 orders_lab.py build --workdir lab-work
python3 orders_lab.py verify-local --workdir lab-work
python3 orders_lab.py self-test --workdir lab-work
```

Expected output:

```text
BUILT lab-work/orders-0042: 3 files, 30 records
VERIFIED orders-0042: 3 files, 30 records
PASS failure drill: manifest omits a required partition: ...
PASS failure drill: declared object is absent: ...
PASS failure drill: object bytes changed: ...
PASS failure drill: checksum matches but JSON is invalid: ...
PASS failure drill: reader is denied: 403 Forbidden
```

`self-test` uses only local copies and makes no Azure requests. If the build path already exists, the program refuses to overwrite it. Use a fresh `--workdir` for a clean repetition; preserve the original sample for later checksum comparison.

Review the manifest:

```bash
python3 -m json.tool lab-work/orders-0042/_manifest.json
find lab-work/orders-0042 -type f -print | sort
```

Check that it declares three data keys, each with ten records and offset range `[0, 10)`, and `total_records: 30`. The manifest must not list itself as a data object.

## 7. Publish to Azure

### 7.1 Set a run-specific prefix

Use the account/container from Section 4. Set the unique `LAB_RUN_ID` in both prefixes:

```bash
export AZURE_STORAGE_ACCOUNT="<your-storage-account>"
export AZURE_CONTAINER="<your-dedicated-container>"
export LAB_RUN_ID="orders-lab-20261222-a1b2"
export DATA_PREFIX="lab/${LAB_RUN_ID}/landing/orders"
export CONTROL_PREFIX="lab/${LAB_RUN_ID}/control/orders"
```

The data and control prefixes are separate so a future Blob-created event filter can target only data. Verify the Azure CLI principal as the publisher:

```bash
az account show --query '{tenant:tenantId,user:user.name}' --output table
```

### 7.2 Upload data, then the manifest

Run:

```bash
python3 orders_lab.py publish \
  --workdir lab-work \
  --account "$AZURE_STORAGE_ACCOUNT" \
  --container "$AZURE_CONTAINER" \
  --data-prefix "$DATA_PREFIX" \
  --control-prefix "$CONTROL_PREFIX"
```

Expected:

```text
PUBLISHED orders-0042: 3 data files, manifest last
```

That result means all four Azure CLI upload calls returned success in the intended order. It does **not** mean an independent reader has verified the stored bytes. It also does not independently prove Kafka delivered every expected source event; the lab's expected ranges are a fixed fixture contract.

The expected object names are:

```text
lab/<LAB_RUN_ID>/landing/orders/orders-0042/data/partition=0/offsets=000000000000-000000000009.jsonl.gz
lab/<LAB_RUN_ID>/landing/orders/orders-0042/data/partition=1/offsets=000000000000-000000000009.jsonl.gz
lab/<LAB_RUN_ID>/landing/orders/orders-0042/data/partition=2/offsets=000000000000-000000000009.jsonl.gz
lab/<LAB_RUN_ID>/control/orders/orders-0042/_manifest.json
```

If an upload fails, the Python command stops and does not publish the manifest. Do not remove `--if-none-match` or add overwrite behavior to make a rerun pass. First sign in as the reader and reconcile any objects whose upload result was ambiguous. If the object is present and its bytes match the intended local file, preserve it. If different bytes exist under that immutable name, stop and use a new explicitly named delivery/correction.

## 8. Verify with the reader identity

Sign in as the verifier and check which principal is active:

```bash
az logout
az login --tenant "$AZURE_TENANT_ID"
az account set --subscription "$AZURE_SUBSCRIPTION_ID"
az account show --query '{tenant:tenantId,user:user.name}' --output table
```

Now run the verifier:

```bash
python3 orders_lab.py verify-cloud \
  --workdir lab-work \
  --account "$AZURE_STORAGE_ACCOUNT" \
  --container "$AZURE_CONTAINER" \
  --data-prefix "$DATA_PREFIX" \
  --control-prefix "$CONTROL_PREFIX"
```

Expected:

```text
VERIFIED orders-0042: 3 cloud files, 30 records
```

The reader fetched the manifest and each listed object from Azure into a fresh temporary directory and validated those downloaded bytes. `VERIFIED` is a result of this program, not an Azure property. A production verifier would record a durable status and evidence—feed, batch ID, manifest identity, verified object versions, expected/observed counts, timestamp, and failure details—in an operations table or equivalent ledger.

### Permission checks

While signed in as the reader:

1. `verify-cloud` must succeed for this lab's four blobs.
2. Uploading a disposable test blob should be denied.
3. Reading a different private container should be denied unless the reader is explicitly assigned there.

While signed in as the publisher:

1. Uploading the lab objects to the authorized container should succeed.
2. A second create-only upload to an existing key should fail with a precondition/conflict.
3. Do **not** infer that the publisher cannot delete: the lab's built-in `Storage Blob Data Contributor` role allows delete. The lab container isolation limits the blast radius; production should use a custom role or a different boundary if delete must be prohibited.

Do not use an administrator's success to claim the reader path works. `403` is a permission outcome; it is not proof that a blob is absent.

## 9. Failure drills

Run local drills first:

```bash
python3 orders_lab.py self-test --workdir lab-work
```

Each drill changes a temporary in-memory copy. The expected failure reasons demonstrate why a presence check alone is not enough:

| Drill | Expected result | What it teaches |
| --- | --- | --- |
| Manifest omits partition 2 | File-set mismatch | The independent expected scope must not be copied from the manifest |
| Declared object cannot be fetched | Not-found failure | A manifest reference does not create the object |
| One stored byte changes | SHA-256 mismatch | Matching file name and size do not establish byte integrity |
| Bytes and SHA-256 agree but one JSON value is `NaN` | JSON parsing failure | A checksum can faithfully identify invalid content |
| Reader returns `403` | Permission error surfaces | Access denied must not be converted to not-found or retried as an upload |

### Cloud timeout/retry discussion

This lab does not inject a real network timeout. Reason through the sequence:

```text
publisher sends upload
    ├─ Azure commits object; response is lost
    └─ or Azure never commits object
```

The publisher cannot distinguish those outcomes from a timeout alone. Do not immediately overwrite or advance the source checkpoint. Reconcile the exact key as the reader, compare downloaded bytes with the intended local digest, then:

- matching object → keep it and continue the same delivery;
- confirmed absent object → retry with create-only semantics;
- different bytes or still ambiguous → stop, preserve evidence, and escalate or publish an explicit correction under a new key.

### File completion versus batch completion

Azure emits a blob-created event for committed blob operations. For ADLS Gen2 append workflows, configure the event subscription to select `FlushWithClose` when the event must represent a fully committed file. Snowpipe auto-ingest reacts to storage events for **individual objects**; it does not read this manifest as a batch barrier.

If three files are expected but the first two have finalized, Snowpipe can load those two while the third is still being produced. Storage can confirm that each uploaded object is finalized, but it cannot know that the Kafka producer intended ten more records. Use:

- **Verify, then load:** run the verifier first and issue a batch `COPY INTO` for the exact verified file list when raw must not see a partial batch.
- **Load raw as files arrive:** allow Snowpipe to load individual objects, but gate downstream publication until `VERIFIED`, Snowflake per-file outcomes, and expected source offsets/counts reconcile.
- **Independent streaming files:** omit the batch manifest only when each finalized file is a legitimate delivery unit and the consumer does not require an atomic cross-file window.

If a real Snowpipe or storage-event subscription is enabled on the lab container, stop and re-scope it before this exercise; otherwise the files may be consumed before the lab verifies them.

## 10. Failure handling and operational evidence

Keep these states distinct in a production delivery ledger:

```text
EXPECTED -> PUBLISHING -> PUBLISHED -> VERIFYING -> VERIFIED -> LOADED -> RELEASED
                 \                    \             \
                  -> FAILED             -> FAILED     -> FAILED
```

They are an example application state machine, not Azure or Snowflake built-in statuses. Record the reason and the last successful boundary for each failure.

| Failure | Do | Do not |
| --- | --- | --- |
| Upload denied | Fix the publisher's scoped role or authentication, then retry the same immutable delivery | Use an account key or an administrator identity as a shortcut |
| Upload timeout | Read/reconcile the exact object with the verifier identity and compare bytes | Assume failure and overwrite, or assume success and advance source offsets |
| Manifest missing | Keep the delivery unverified; investigate the producer run and publish it only after all declared files are confirmed | Treat the arrival of one data file as a complete batch |
| Manifest present but file missing | Report batch ID and key; recover exact bytes or publish a governed correction | Edit the manifest silently to omit the missing file |
| `403` while reading | Check the actual reader role, container scope, and encryption/key policy | Report “not found” or retry forever |
| Checksum or JSON failure | Quarantine the delivery from consumers and preserve evidence | Change the checksum in the manifest to whatever bytes happened to arrive |
| Verifier stops running | Alert on a verifier heartbeat/deadline independently of producer upload alerts | Infer verification success from no errors or no notifications |

For a basic operations dashboard, track expected batch deadline, latest manifest time, latest verified time, verifier heartbeat, missing file count, checksum/parse failures, upload retries, and deliveries held from release. Snowflake load status is a separate signal and is outside this lab's completion condition.

## 11. Cleanup

Cleanup requires a principal authorized to delete blobs. First inspect the exact account, container, and run ID. List and review these four exact names before deleting anything:

```bash
az account show --query '{subscription:id,tenant:tenantId,user:user.name}' --output table
az storage blob list \
  --auth-mode login \
  --account-name "$AZURE_STORAGE_ACCOUNT" \
  --container-name "$AZURE_CONTAINER" \
  --prefix "lab/${LAB_RUN_ID}/" \
  --query '[].name' --output tsv
```

Only after confirming the list contains this lab run's objects, an authorized administrator can delete each exact key:

```bash
az storage blob delete \
  --auth-mode login --account-name "$AZURE_STORAGE_ACCOUNT" \
  --container-name "$AZURE_CONTAINER" \
  --name "lab/${LAB_RUN_ID}/landing/orders/orders-0042/data/partition=0/offsets=000000000000-000000000009.jsonl.gz"

az storage blob delete \
  --auth-mode login --account-name "$AZURE_STORAGE_ACCOUNT" \
  --container-name "$AZURE_CONTAINER" \
  --name "lab/${LAB_RUN_ID}/landing/orders/orders-0042/data/partition=1/offsets=000000000000-000000000009.jsonl.gz"

az storage blob delete \
  --auth-mode login --account-name "$AZURE_STORAGE_ACCOUNT" \
  --container-name "$AZURE_CONTAINER" \
  --name "lab/${LAB_RUN_ID}/landing/orders/orders-0042/data/partition=2/offsets=000000000000-000000000009.jsonl.gz"

az storage blob delete \
  --auth-mode login --account-name "$AZURE_STORAGE_ACCOUNT" \
  --container-name "$AZURE_CONTAINER" \
  --name "lab/${LAB_RUN_ID}/control/orders/orders-0042/_manifest.json"
```

If soft delete or versioning is enabled, deletion can leave recoverable versions and associated retention/storage cost. Follow the account's retention policy; do not purge versions or delete a shared storage account/resource group for this lab. Local artifacts are under `object-storage-lab/lab-work/`; remove that exact lab workspace when you no longer need it.

## 12. Acceptance criteria and extensions

The lab is complete when all are true:

- the local verifier accepts the batch and reports 30 records;
- the failure drills reject missing partitions, missing objects, changed bytes, invalid JSON, and a denied reader;
- the publisher writes all three data blobs before the manifest;
- the separate verifier identity reads the cloud manifest and all three data blobs and reports `VERIFIED`;
- the reader cannot write, and the observed publisher permissions match the documented lab role;
- the learner can explain why `VERIFIED`, Snowpipe's per-file load status, and business-quality approval are three separate outcomes;
- test objects are removed or retained intentionally under the account policy.

Optional extensions:

1. Replace the fixture with a Kafka Connect sink output. Define how the connector's committed offsets relate to each file and how a batch boundary is chosen across partitions.
2. Store `VERIFIED` and per-file observations in an append-only Snowflake operations table or a durable orchestration database; make transitions idempotent by `(feed, batch_id, manifest version)`.
3. Add an Azure Event Grid subscription only after verification is understood. Compare per-object Snowpipe auto-ingest with verifier-gated batch `COPY INTO`; prove whether partial raw loads are acceptable.
4. Add schema validation and a quarantine/replay workflow without modifying the original immutable object.
5. Use an Azure custom data role without delete, and test it with separate identities in a disposable container.

## References

- [Azure CLI: upload and download blobs](https://learn.microsoft.com/en-us/cli/azure/storage/blob)
- [Authorize blob access with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory)
- [Assign Azure roles for blob data access](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
- [Azure Blob Storage as an Event Grid source](https://learn.microsoft.com/en-us/azure/event-grid/event-schema-blob-storage)
- [Snowflake: automated Snowpipe file loading](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-auto)
- [Companion: Files in object storage](01_files_in_object_storage.md)
