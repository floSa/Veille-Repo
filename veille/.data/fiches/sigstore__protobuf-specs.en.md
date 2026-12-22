# sigstore/protobuf-specs

> **Protobuf definitions** of Sigstore messages and generated code, for client authors.

## The problem
Clients in several languages must serialize the same signing messages.

## What it actually does
Describes bundle, trustroot and Rekor.
`make all` runs containers that regenerate the Go and Python bindings; `gen/` also contains Ruby, Rust and TypeScript.

## How it is wired
```mermaid
flowchart TD
  P["protos"] --> M["Makefile"]
  S["service-protos/rekor/v2"] --> M
  M --> B["protoc-builder"]
  B --> G["gen/pb-go"]
  B --> Y["gen/pb-python"]
  P --> J["java"]
```

## Trying it
```bash
make all
```

## Cost and gotchas
Docker as a non-root user to regenerate. The JSON schemas were removed in 2025.

## What it is not
Not a signing tool: to sign, you need a Sigstore client.
The "service builder" container is not supported for third parties.

## Alternatives
Not documented.

## For you
Watch it if you sign models or artifacts with Sigstore; the bindings are consumed through a client rather than directly.
