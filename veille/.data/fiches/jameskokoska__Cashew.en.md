# jameskokoska/Cashew

> **Cross-platform Flutter budgeting application** for individuals tracking expenses and goals.

## The problem
Tracking budgets, subscriptions and debts in a spreadsheet requires tedious discipline.

## What it actually does
Budgets by period, limits by category, goals, multi-currency, CSV and Google Sheets import, biometric lock, sync and backup through Google Drive. Local Drift database and Firebase.

## How it is wired
```mermaid
flowchart TD
  P["lib/pages"] --> F["functions.dart"]
  W["lib/widgets"] --> F
  F --> DB["lib/database Drift"]
  DB --> S["drift_schemas"]
  F --> FB["firebase_options.dart"]
  W --> BP["budget/packages"]
```

## Trying it
```bash
flutter build appbundle --release
```
The application is also available on the stores and as a PWA.

## Cost and gotchas
Google sign-in is used for access and backup. The application generates revenue, details of the offers not documented.

## What it is not
Not a project open to contributions: pull requests are refused. No bank sync announced.

## Alternatives
No alternative named in the README.

## For you
Skip: personal finance tool; the code can at most serve as an example of Flutter with a local database.
