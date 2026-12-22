# dora-team/dora.dev

> **Source code of the DORA site on software delivery performance.**

## The problem
Measuring and improving delivery requires shared benchmarks.
Without them, every team invents its own indicators.

## What it actually does
A Hugo site with articles on capabilities and research.
Embedded Svelte tools: Quick Check, ROI calculator, DORA model.
Hosted on Firebase and tested with Playwright.

## How it is wired
```mermaid
flowchart TD
  CONT["hugo/content"] --> TH["themes/dora-2025"]
  DATA["hugo/data"] --> TH
  QC["svelte/quick-check"] --> TH
  ROI["svelte/roi-calculator"] --> TH
  TH --> FB["firebase.json"]
  PW["test/playwright"] --> FB
```

## Trying it
No command documented in the README; the site is read on dora.dev.

## Cost and gotchas
Free. Code under Apache 2.0, content under CC BY 4.0 with attribution.

## What it is not
It is not a tool that measures your pipeline.
The repository serves the site, not a reusable library.

## Alternatives
None cited in the README.

## For you
Worth watching: DORA metrics are a reference for framing an MLOps effort.
