# ocpi/ocpi

> **OCPI specification** for charging roaming between electric vehicle operators.

## The problem
Without a common protocol, each charge point operator would have to interface separately with each provider.

## What it actually does
Defines the Locations, Sessions, CDR, Tariffs, Tokens, Commands and Charging Profiles modules.
Version 2.3.0 separates the core from the Payments and Bookings modules, on distinct branches.
Edition 2, with invoice reconciliation, is announced as planned.

## How it is wired
```mermaid
flowchart TD
  C["Spécification cœur"] --> P["Module Payments"]
  C --> B["Module Bookings"]
  C --> L["mod_locations"]
  C --> S["mod_sessions"]
  C --> D["mod_cdrs"]
  C --> T["types.asciidoc"]
```

## Trying it
No command: it is a document to read, on the `2.3.0/release/*` branches.

## Cost and gotchas
Free to read. The `master` branch is no longer authoritative, and OCPI 3 development is reserved for foundation contributors.

## What it is not
Not an implementation or a server. Version tags do not yet cover Bookings 1.1.

## Alternatives
None named in the README.

## For you
Watch if you process charging data: the CDR and Sessions schemas structure the datasets to analyse.
