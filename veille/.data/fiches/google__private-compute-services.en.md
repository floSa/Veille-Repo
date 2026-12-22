# google/private-compute-services

> **Android services** acting as a protective bridge between the Private Compute Core and the cloud.

## The problem
Features that read sensitive data must not have free access to the network.

## What it actually does
Exposes limited APIs: private information retrieval, federated computation, HTTP download and protected download with a transparency log. The code is published to allow auditing.

## How it is wired
```mermaid
flowchart TD
  CFG["continuous.cfg"] --> KB["kokoro_build.sh"]
  KB --> BSH["build.sh"]
  BSH --> BZ["use_bazel.sh"]
  BZ --> WS["WORKSPACE"]
  WS --> SRC["src/com"]
  SRC --> PD["Protected Download"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Built with Bazel. A small number of dependencies remain closed.

## What it is not
Not a library to integrate into your application. The code alone does not prove what runs on a given device.

## Alternatives
None cited; `Federated compute` and `Private retrieval` are open dependencies to read.

## For you
Keep an eye on it if you work on federated learning or privacy, as an example of a real architecture.
