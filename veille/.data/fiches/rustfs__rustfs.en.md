# rustfs/rustfs

> **Distributed object storage** compatible with S3, written in Rust, for data lakes and AI.

## The problem
Self-hosting S3 storage under a permissive license, without the constraints of AGPL.

## What it actually does
S3 API, versioning, encryption, lifecycle, replication and repair.
Single-node or distributed mode with erasure coding, web console.
Iceberg REST catalog and MinIO disk compatibility in preview.

## How it is wired
```mermaid
flowchart TD
  C["client S3"] --> API["api/mod.rs"]
  API --> IAM["iam/lib.rs"]
  API --> O["object.rs"]
  O --> SD["set_disk/mod.rs"]
  SD --> EC["erasure/coding"]
  SD --> D["disk_store.rs"]
```

## Trying it
```bash
mkdir -p data logs
chown -R 10001:10001 data logs
docker run -d -p 9000:9000 -p 9001:9001 -v $(pwd)/data:/data -v $(pwd)/logs:/logs rustfs/rustfs:latest
```

## Cost and gotchas
Change the default `rustfsadmin` credentials. The mounts must belong to UID 10001. A single-disk node cannot be expanded in place.

## What it is not
Not a transparent replacement for MinIO: objects encrypted by MinIO are unreadable. The performance comparisons come from the vendor.

## Alternatives
MinIO: the reference the README compares itself to, under AGPL.

## For you
Worth watching: a serious candidate for MLflow or DVC artifact storage, to be tested before putting critical data in it.
