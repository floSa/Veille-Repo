# zanfranceschi/rinha-de-backend-2026

> **Closed backend contest under constraints: fraud detection by vector search.**

## The problem
It is rare to compare service architectures under the same CPU and memory limits.

## What it actually does
Describes the challenge and its rules in `docs`.
A C generator produces the reference data, k6 scripts measure the solutions.
Participants register through a JSON file.

## How it is wired
```mermaid
flowchart TD
  DG["data-generator/main.c"] --> RE["references.json.gz"]
  RE --> DC["test/docker-compose.yml"]
  MC["mcc_risk.json"] --> DC
  PJ["participants JSON"] --> DC
  DC --> K6["test/test.js - k6"]
```

## Trying it
No command documented in the README: see `docs/en/README.md`.

## Cost and gotchas
Free. The edition is closed and the results are published on rinhadebackend.com.br.

## What it is not
It is not a fraud detection solution: it is a problem statement and a test bench. With no declared license, reuse is not framed.

## Alternatives
Previous editions (2023, 2024, 2025) are cited, on other themes.

## For you
Worth watching: a reproducible vector search benchmark under constraints is instructive for model serving.
