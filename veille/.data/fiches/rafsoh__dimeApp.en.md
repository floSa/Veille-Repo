# rafsoh/dimeApp

> **Personal expense tracker** for iOS, free, without ads.

## The problem
Budget apps often impose a subscription or advertising.

## What it actually does
Expense entry, budgets per category, recurring expenses, charts, widgets, biometric lock and iCloud sync. The code diagram also shows an Android port folder that the README does not mention.

## How it is wired
```mermaid
flowchart TD
  A["AppDelegate.swift"] --> B["ContentView.swift"]
  B --> C["ExpenditureWidget"]
  D["Localizations"] --> B
  E["dimeTests"] --> B
  F["fastlane/Fastfile"] --> G["dime.xcodeproj"]
```

## Trying it
```bash
git clone https://github.com/rarfell/dimeApp.git
```
Then open `dime.xcodeproj` in Xcode.

## Cost and gotchas
Free on the App Store; Xcode to build. Sync depends on iCloud.

## What it is not
Not a bank aggregator or an accounting tool: entry is manual.

## Alternatives
None cited in the README.

## For you
Skip: a personal iOS app, with no component useful for data.
