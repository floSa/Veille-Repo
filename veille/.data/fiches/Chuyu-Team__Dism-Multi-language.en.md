# Chuyu-Team/Dism-Multi-language

> **Translation files and rules** of the Windows utility Dism++, for its contributors.

## The problem
A utility developed in Simplified Chinese remains inaccessible to others. A place is needed to translate and maintain the rules.

## What it actually does
Hosts the XML language files, the cleanup and optimization rules in `Data.xml`, the official site www.chuyu.me and the PHP crash-statistics backend `chuyu-analysis`. RCMake packages the resources.

## How it is wired
```mermaid
flowchart TD
  DX["Data.xml"] --> LG["Languages/fr.xml"]
  LG --> RC["RCMake/RCMake.cpp"]
  SL["Languages.sln"] --> RC
  IDX["www.chuyu.me index.html"] --> DOC["en/library/start.md"]
  CR["crash_report.php"] --> ST["statistics.php"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free under MIT. This repository is only useful to those who use or translate Dism++ on Windows.

## What it is not
It is not the source code of Dism++ itself. According to the README, there is no program here to download or launch.

## Alternatives
Not documented.

## For you
Skip it, since these are translation resources for a Windows system tool, with no data or AI use.
