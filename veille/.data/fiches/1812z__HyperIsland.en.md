# 1812z/HyperIsland

> **An LSPosed module** that turns HyperOS notifications into a dynamic island, for Android users.

## The problem
HyperOS notifications and toasts scatter attention.
The download manager does not offer this presentation.

## What it actually does
It shows downloads and notifications in an island, with pause, resume and cancel.
It adds glass effects, a persistent island and toast interception.
An optional summary goes through an OpenAI-compatible model.

## How it is wired
```mermaid
flowchart TD
  APP["MainActivity.kt"] --> SET["SettingsPage.kt"]
  SET --> PREF["Préférences"]
  PREF --> CFG["ConfigManager.kt"]
  MOD["HyperIslandModule.kt"] --> UI["Hooks SystemUI"]
  UI --> DATA["IslandDataManager.kt"]
  APP --> AI["AiConfigService.kt"]
```

## Trying it
```bash
./android/gradlew -p android :app:assembleRelease
```

## Cost and gotchas
A HyperOS 3 or 4 phone with LSPosed, hence a modified device; JDK 21 to compile.
The AI summary sends notification content to the chosen provider.

## What it is not
It is not a standalone app without LSPosed.
It is not a module for other Android skins.

## Alternatives
No alternative named in the README.

## For you
Skip it: phone customization, with no professional value.
