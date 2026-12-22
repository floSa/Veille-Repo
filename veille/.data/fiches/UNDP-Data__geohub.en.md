# UNDP-Data/geohub

> **UNDP geospatial visualisation portal**: maps, datasets, stories and dashboards.

## The problem
Publishing and exploring geographic data requires connecting tiles, catalogues, storage and interface.

## What it actually does
SvelteKit application with a server API, a PostgreSQL database (Drizzle) and Azure Blob storage.
Relies on pg_tileserv, a COG raster server and STAC catalogues.
A separate service produces static map images.
pnpm monorepo with reusable components and Kubernetes manifests.

## How it is wired
```mermaid
flowchart TD
UI["Interface GeoHub"] --> API["routes API"]
API --> SRV["lib/server"]
SRV --> DB["PostgreSQL"]
SRV --> BL["Azure Blob"]
SRV --> GEO["pg_tileserv, cogserver, STAC"]
API --> IMG["static-image-api"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
A multi-service stack and Azure storage at your expense.
The ingestion processing lives in other repositories.

## What it is not
Not a mapping library ready to integrate.
Not a complete desktop GIS system.

## Alternatives
None named in the README.

## For you
Watch if you do geospatial data, for the STAC and tiles architecture; otherwise too heavy to run.
