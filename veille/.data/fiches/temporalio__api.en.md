# temporalio/api

> **Protobuf and OpenAPI definitions** of Temporal's public API, for those who generate clients.

## The problem
Talking to Temporal without a formal contract risks out-of-sync clients.
Breaking changes go unnoticed without checks.

## What it actually does
Contains the `.proto` files of the workflow and operator services, with messages and enums.
The Makefile checks compatibility with buf and regenerates the OpenAPI descriptions.
Temporary exceptions in `buf.yaml` allow breakage for unreleased features.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> BF["buf.yaml"]
  MK --> OA["openapi/openapiv3.yaml"]
  BF --> WS["workflowservice/v1/service.proto"]
  WS --> WR["request_response.proto"]
  WR --> HI["history/v1/message.proto"]
  WR --> CO["command/v1/message.proto"]
  HI --> CM["common/v1/message.proto"]
```

## Trying it
Installed as a git submodule in a project. After changing the proto files:
```bash
make
```

## Cost and gotchas
Free, MIT license. `make` also requires Rust, because it installs and runs `nex-gen`.

## What it is not
It is neither the Temporal server nor a ready-to-use SDK.
API breakage may occur during the development of new features.

## Alternatives
No alternative named in the README.

## For you
Watch it if you orchestrate pipelines with Temporal: the API contract is the reference, but you normally go through an SDK.
