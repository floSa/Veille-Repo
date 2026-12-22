# Alex313031/thorium

> **A Chromium-derived browser, compiled with per-processor-profile optimisations.**

## The problem
Standard Chromium builds are not optimised for each processor and remove options.

## What it actually does
Applies its patches to stable Chromium and compiles with ThinLTO, PGO and SIMD.
Restores tab and download controls, codecs and Manifest V2.
Disables Privacy Sandbox by default and preinstalls uBlock Origin on new profiles.

## How it is wired
```mermaid
flowchart TD
  A["get_repo.py"] --> B["setup.py"]
  B --> F["patch_scripts/series"]
  F --> E["other"]
  E --> G["src"]
  D["args.gn"] --> C["build.py"]
  G --> C
  C --> L["infra"]
```

## Trying it
No command documented in the README: see `BUILDING.md` or the published binaries.

## Cost and gotchas
Free under BSD-3-Clause. Pick the binary matching your processor, otherwise it will not start.

## What it is not
Not all of Chromium is in the repository.
Version availability varies by platform, and security fixes depend on a personal project.

## Alternatives
ungoogled-chromium, cromite: cited as sources of patches, for other privacy choices.

## For you
Skip it: a browser maintained by one person carries a security risk for a gain the README does not quantify.
