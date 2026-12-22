# SAP/openui5

> **SAP's JavaScript framework for responsive enterprise web applications.**

## The problem
Building consistent enterprise interfaces from scratch takes a long time.

## What it actually does
Client-side HTML5 rendering with a large library of controls.
Data binding to JSON, XML and OData models.
Libraries organised under src, around the sap.ui.core foundation.
UI5 CLI is the recommended tool for dependencies and builds.

## How it is wired
```mermaid
flowchart TD
  CORE["src/sap.ui.core"] --> M["src/sap.m"]
  CORE --> F["src/sap.f"]
  CORE --> MDC["src/sap.ui.mdc"]
  M --> I["src/sap.ui.integration"]
  GR["grunt/tasks"] --> CORE
  B["lib/builder/builder.mjs"] --> M
```

## Trying it
No command in the README; it points to UI5 CLI and the Developer Guide.

## Cost and gotchas
Free under Apache-2.0, with third-party modules under their own licences.

## What it is not
Neither an SAP business product nor a back end: only the interface layer.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have to deliver interfaces in an SAP environment.
