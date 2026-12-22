# RIP-Comm/sossoldi

> **Flutter application** for tracking wealth and expenses, to replace a personal spreadsheet.

## The problem
Tracking accounts, expenses and investments in a spreadsheet is tedious and requires knowing how to build one.

## What it actually does
Data is stored locally in a SQLite database with migrations.
The first phase targets expenses, income, balances, basic statistics and a dashboard.
The code also contains backup services and an Enable Banking bank connection; investments, taxes and multi-currency are announced as goals.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> routes["routes.dart"]
  routes --> dash["dashboard_page.dart"]
  dash --> prov["providers"]
  prov --> db["sossoldi_database.dart"]
  db --> mig["migrations"]
  bank["enable_banking"] --> db
  bak["backup_service.dart"] --> db
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. No stable version yet; the PSD2 bank connection goes through a third-party service.

## What it is not
It is not a finished product: the feature list is partly a plan.
It is not an online service.

## Alternatives
No alternative named in the README, apart from the spreadsheet it wants to replace.

## For you
Skip for a data profile: a still incomplete personal application, with no reusable building block for your pipelines.
