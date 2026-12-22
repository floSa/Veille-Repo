# gaul/s3proxy

> Proxy exposing the S3 API in front of Azure, GCS, Swift, SFTP or the local disk.

## The problem
Code written for S3 does not talk to other object stores.
Testing without an Amazon account requires a local substitute.

## What it actually does
Receives S3 requests and translates them to the backend configured by a properties file.
Lets you assign buckets to distinct backends and add middlewares (read-only, latency, alias).
Can also be embedded in a Java application.
Many S3 features are missing: bucket policies, lifecycle, notifications, object lock, tagging.

## How it is wired
```mermaid
flowchart TD
  pom["pom.xml"] --> mn["src/main"]
  dk["Dockerfile"] --> pom
  k8["examples/kubernetes"] --> dk
  ts["src/test"] --> mn
  s3["s3-tests"] --> mn
  enc["docs/Encryption.md"] --> mn
```

## Trying it
```bash
mkdir /tmp/s3proxy
chmod +x s3proxy
s3proxy --properties s3proxy.conf
curl --request PUT http://localhost:8080/testbucket
curl http://localhost:8080/
```

## Cost and gotchas
Java 17 or later outside Docker. Limits vary by backend (ETag, versioning, encryption): check the table in the README.
The anonymous access example (`s3proxy.authorization=none`) must not be exposed.

## What it is not
Not a complete storage server: S3 compatibility is broad but partial.
The `filesystem` backend does neither versioning nor server-side encryption.

## Alternatives
- minio: similar functions when you want local storage.
- s3mock: Adobe's S3 mock for tests.
- Zenko: comparable multi-cloud approach.

## For you
Adopt it for testing S3 data pipelines locally or porting S3 code to Azure or GCS, without an Amazon account.
