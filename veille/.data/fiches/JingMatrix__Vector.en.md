# JingMatrix/Vector

> **An Xposed-compatible Zygisk module for ART hooking, for rooted Android.**

## The problem
Changing the behavior of Android apps without touching their APKs requires an instrumentation framework.

## What it actually does
Injects itself via Zygisk, exposes a daemon over Binder and loads modules that place hooks in memory. A manager administers modules and scopes. Android 8.1 to 17 beta.

## How it is wired
```mermaid
flowchart TD
  Z["zygisk Main.kt"] --> B["BridgeService.kt"]
  B --> V["VectorService.kt"]
  V --> DB["ModuleDatabase.kt"]
  UI["MainActivity.kt"] --> DC["DaemonClient.kt"]
  Z --> H["HookBridge.kt"]
  H --> N["native_api.cpp"]
```

## Trying it
No documented commands: install the module via Magisk or KernelSU, then reboot.

## Cost and gotchas
Free. Requires a rooted device with Zygisk; third-party modules get access to the targeted apps.

## What it is not
Not a rooting tool nor a collection of modules. Its in-memory hooks open a real security risk.

## Alternatives
- LSPosed: upstream project, cited in the credits.

## For you
No data or AI interest, and it assumes a rooted phone.
