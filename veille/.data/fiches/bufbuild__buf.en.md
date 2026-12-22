# bufbuild/buf

> **Protobuf toolchain** replacing protoc and its scripts, for API teams.

## The problem
Hand-rolled `protoc -I` calls drift out of sync, and a schema break is discovered when clients fail.

## What it actually does
Compiles, formats and lints `.proto` files with its own compiler.
`buf breaking` compares the schema with a branch, an archive or a registry module.
`buf generate` drives plugins from `buf.gen.yaml`, locally or remotely.
`buf push` publishes to the Buf Schema Registry.

## How it is wired
```mermaid
flowchart TD
  cmd["cmd/buf"] --> logic["private/buf"]
  lint["cmd/protoc-gen-buf-lint"] --> logic
  yaml["buf.yaml"] --> pkg["private/bufpkg"]
  logic --> pkg
  proto["proto/buf"] --> gen["private/gen"]
  pkg --> gen
```

## Trying it
```bash
brew install bufbuild/buf/buf
buf config init
buf build
buf lint
buf breaking --against '.git#branch=main'
buf generate
```

## Cost and gotchas
The core CLI works without an account. Remote plugins, generated SDKs and server-side checks go through the registry and an account.
Commands under `buf beta` may change without notice.

## What it is not
Not an RPC framework: for that the README points to ConnectRPC.
Useful only if you already write Protobuf schemas.

## Alternatives
The README only names `protoc`, with no repository: keeping it is enough for a single file with no compatibility check.

## For you
Watch it: interesting as soon as a model service exposes gRPC, since breaking-change checks in CI avoid breaking clients; useless in pure REST.
