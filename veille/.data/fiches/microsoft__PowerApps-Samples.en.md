# microsoft/PowerApps-Samples

> **Code samples** for Power Apps and Dataverse, meant for developers on the Microsoft platform.

## The problem
Documentation alone does not show how to chain calls to the platform's APIs.

## What it actually does
Gathers examples for Dataverse (SOAP services and Web API), model-driven and canvas apps, component controls, portals, AI Builder and PowerShell scripts.

## How it is wired
```mermaid
flowchart TD
  A["component-framework"] --> B["dataverse/webapi"]
  C["portals"] --> B
  D["model-driven-apps"] --> B
  E["powershell/admin-center"] --> F["dataverse/orgsvc"]
  G["ai-builder"] --> F
```

## Trying it
No command documented in the README.

## Cost and gotchas
The examples assume a Power Platform environment, whose licence is paid depending on the Microsoft plan; the README gives no detail.

## What it is not
Not a library nor an SDK: illustrative code to adapt, with no production guarantee.

## Alternatives
None mentioned in the README.

## For you
Ignore: of interest only if your organisation builds on Power Platform, which is not a common data or MLOps tool.
