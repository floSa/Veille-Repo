# Azure/azure-sdk-for-net

> **.NET client libraries** for calling and administering Azure services from an application.

## The problem
Calling each Azure API by hand imposes repeated authentication, retries and logging.
Behaviors differ from one service to another.

## What it actually does
Provides per-service packages, client and management, under the Azure.* and Azure.ResourceManager.* namespaces.
The new ones share HTTP retries, logging, transport and authentication through Azure.Core.
The old Microsoft.Azure.* versions remain.

## How it is wired
```mermaid
flowchart TD
  DEV["Développeur"] --> INF["Inference clients"]
  INF --> PIPE["HTTP pipeline"]
  PIPE --> AZ["Service Azure AI"]
  DEV --> MGMT["Management libraries"]
  MGMT --> ARM["Azure Resource Manager"]
```

## Trying it
No global command documented: each library has its README in the sdk folder.

## Cost and gotchas
The SDK is free, but Azure services are billed by usage.
Telemetry enabled by default; turn it off with AZURE_TELEMETRY_DISABLED=true or IsTelemetryEnabled.

## What it is not
Not the Python SDK: .NET only.
The authors advise against preview packages for production.

## Alternatives
not documented in the README.

## For you
Skip it for data or ML in Python; useful only if your team serves its applications in .NET on Azure.
