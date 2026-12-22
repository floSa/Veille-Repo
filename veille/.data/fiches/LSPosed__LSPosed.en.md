# LSPosed/LSPosed

> Xposed-compatible Android **hooking framework**, for users of rooted phones.

## The problem
Changing an application's behaviour otherwise requires modifying its APK.

## What it actually does
Injects an ART runtime in memory via Magisk, which loads Xposed modules.
A manager application sets each module's scope and displays the logs.
Disabling the module and rebooting restores the system.

## How it is wired
```mermaid
flowchart TD
  M["Magisk / Riru"] --> L["Main.java loader"]
  L --> S["Startup.java"]
  S --> B["LSPosedBridge.java"]
  B --> H["HookBridge.java"]
  A["Manager app"] --> D["Manager service"]
  D --> C["ConfigManager.java"]
```

## Trying it
No documented command: install Magisk v24+, then LSPosed in Magisk and reboot.

## Cost and gotchas
Root required, with risk to the system and the device's security.
Third-party modules act inside other applications.

## What it is not
Not a tool for a non-rooted phone.
Only reports from the latest debug build are accepted.

## Alternatives
- EdXposed: the fork's original repository.

## For you
Skip: Android customisation, unrelated to your work.
