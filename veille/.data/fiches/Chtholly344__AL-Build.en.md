# Chtholly344/AL-Build

> GitHub workflows that rebuild a modified APK or XAPK of a mobile game, per server region.

## The problem
Getting a repackaged mobile game package by hand for each region is slow and repetitive.

## What it actually does
GitHub Actions workflows (APK, XAPK, release publishing) call a script `assets/merge_build.sh`. They sign the package with a test key provided in the repository. A per-region matrix is driven by `config.json.example`. The README is in Chinese, with a warning: delete the result within 24 h, risk of account ban.

## How it is wired
Simplified diagram based on the code's diagram.

```mermaid
flowchart TD
  A["config.json.example"] --> B["generate-release.yml"]
  B --> C["main.yml APK"]
  B --> D["xapk.yml XAPK"]
  C --> E["assets/merge_build.sh"]
  D --> E
  F["assets/key testkey"] --> E
  E --> G["GitHub Release"]
```

## Trying it
No documented command: the README only describes the workflow tree and their tag-based triggering.

## Cost and gotchas
Free, but a GitHub account is needed to run the workflows. Risk of game account ban, signature differs from the original (third-party login broken), KR and HW servers known not to work.

## What it is not
Not a data or AI tool. Not a supported project: the KR and HW issues are "known and never fixed". No license is declared.

## Alternatives
- n0k0m3/PerseusCI: repository cited in the README's "related repositories" section.
- JMBQ01/azurlan: another related repository cited.

## For you
Ignore: unlicensed mobile game mod outside your data/AI/MLOps scope, with account risk.
