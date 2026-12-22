# laoma528/awesome-zhuiju-free

> **Chinese directory** of sites and apps for watching series, with availability checks.

## The problem
Links to video sites change or die quickly.

## What it actually does
Entries live in `resources.json` with notes and risks.
GitHub Actions tests the home pages every day and updates the README.
The list covers streaming, BT, subtitles, TVBox and IPTV.

## How it is wired
```mermaid
flowchart TD
  CAT["resources.json"] --> CHK["check-availability.mjs"]
  CHK --> AV["availability.json"]
  CAT --> SYN["sync-readme.mjs"]
  AV --> SYN
  SYN --> RD["README.md"]
  VAL["validate-data.mjs"] --> CAT
```

## Trying it
No documented command: browse the tables in the README.

## Cost and gotchas
Links probably contrary to copyright, ads, redirects and third-party apps. Sponsor advertising in the README.

## What it is not
The "reachable" status proves neither safety nor legality.
No file is hosted.

## Alternatives
No alternative named for the list itself.

## For you
Skip it: legally and security-risky content, with no data value apart from the idea of automated link checking.
