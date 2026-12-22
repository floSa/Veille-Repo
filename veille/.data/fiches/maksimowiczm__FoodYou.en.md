# maksimowiczm/FoodYou

> A local Android **food diary**, for tracking your nutrition without creating an account.

## The problem
Nutrition apps often require an account and send your meals to their servers.

## What it actually does
Tracks calories, macros, vitamins and minerals with custom goals.
Queries Open Food Facts, USDA FoodData Central and the Swiss food composition database.
Lets you create recipes and scan barcodes. Data stored on the device.

## How it is wired
```mermaid
flowchart TD
  B["settings.gradle.kts"] --> A["app/src"]
  A --> R["shared/resources"]
  A --> S["shared/barcodescanner"]
  A --> DB["app/schemas Room"]
  T["dev scripts de traduction"] --> R
  M["metadata"] --> A
```

## Trying it
No command in the README. Install from app stores, including F-Droid, with a published signing fingerprint.

## Cost and gotchas
Free. With no account, backing up your data is up to you. About a hundred open issues.

## What it is not
Not medical advice nor a service synced across devices. Android only.

## Alternatives
- OpenNutriTracker: another free nutrition tracker.
- Waistline: another free food diary.
- Energize: cited as a similar application.

## For you
Skip it: personal use, with no data or AI building block to reuse at work.
