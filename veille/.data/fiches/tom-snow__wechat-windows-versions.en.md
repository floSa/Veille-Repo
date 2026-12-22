# tom-snow/wechat-windows-versions

> **Archive of old WeChat 3.x Windows installers, with their hashes.**

## The problem
Old versions of an installer disappear and their integrity is hard to verify.

## What it actually does
A GitHub action downloads the latest version, computes its hash and publishes a release.
A script sends notifications of new publications.
Some of the versions earlier than 3.5.0.46 come from web.archive.org.

## How it is wired
```mermaid
flowchart TD
  GA["GitHub Action"] --> DV["scripts/destversion.sh"]
  DV --> REL["scripts/destVersionRelease.sh"]
  ARCH["web.archive.org"] --> REL
  REL --> NOT["scripts/notify.sh"]
  REL --> RM["README.md"]
```

## Trying it
No command documented: you download from the releases.

## Cost and gotchas
Free; proprietary binaries redistributed with no declared license.
Last push more than a year ago.

## What it is not
Not an official Tencent repository and does not cover WeChat 4.x.

## Alternatives
The README points to sister collections (Mac, x86, 4.x) without repository names.

## For you
Skip it: an archive of proprietary installers of no use for data or AI.
