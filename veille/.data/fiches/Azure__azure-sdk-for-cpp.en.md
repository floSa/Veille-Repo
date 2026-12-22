# Azure/azure-sdk-for-cpp

> **C++ client libraries for Azure services, for native application developers.**

## The problem
Calling Azure services in C++ requires handling HTTP, authentication and retries.
Doing it by hand is long and fragile.

## What it actually does
One library per service (storage, Key Vault, identity).
A common core handles responses, errors, retries, long-running operations and cancellation.
Installation through vcpkg and CMake.

## How it is wired
```mermaid
flowchart TD
  ST["sdk/storage"] --> CO["sdk/core"]
  KV["sdk/keyvault"] --> CO
  ST --> ID["sdk/identity"]
  KV --> ID
  ID --> CO
  VC["vcpkg.json"] --> CM["CMakeLists.txt"]
  CM --> CO
```

## Trying it
```bash
vcpkg add port azure-identity-cpp azure-storage-blobs-cpp
```

## Cost and gotchas
An Azure subscription and a C++ compiler are required; the services are billed. Telemetry is on by default and is disabled through an HTTP policy.

## What it is not
The `main` branch does not match the latest published version.
Some packages are in beta.

## Alternatives
None cited in the README.

## For you
Skip: a data or MLOps profile goes through the Python SDKs instead, except for native C++ code.
