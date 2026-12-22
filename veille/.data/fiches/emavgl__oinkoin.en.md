# emavgl/oinkoin

> **Expense tracker**, offline and ad-free, for Android, Linux and Windows.

## The problem
Budgeting apps often send financial data online or display ads.

## What it actually does
Quick expense entry, statistics and charts, with no special permission or network.
The PRO version adds backup, recurring entries, tags and date ranges; it is free via F-Droid.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> rec["lib/records"]
  main --> stat["lib/statistics"]
  main --> set["lib/settings"]
  rec --> serv["lib/services"]
  serv --> mod["lib/models"]
  scr["scripts/"] --> andr["android/app"]
```

## Trying it
No documented command: install from the Play Store, F-Droid or the GitHub releases.

## Cost and gotchas
Free base, paid PRO outside F-Droid. F-Droid may be slow to publish the latest version.

## What it is not
No connection with any cryptocurrency, despite the reported scams.
No online sync.

## Alternatives
- None cited in the README.

## For you
Skip: a personal budgeting app, useful day to day but with no technical contribution for data or AI.
