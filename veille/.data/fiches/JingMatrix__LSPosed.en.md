# JingMatrix/LSPosed

> **The Vector Android hooking framework, inherited from LSPosed, via a Zygisk module.**

## The problem
Customizing Android apps without modifying their APKs requires an instrumentation layer.

## What it actually does
Injects an ART hook engine via Zygisk, keeps Xposed compatibility and offers the libxposed API. A manager talks to a root daemon over Binder.

## How it is wired
```mermaid
flowchart TD
  M["manager/src"] --> MS["services/manager-service"]
  MS --> D["daemon/src"]
  Z["zygisk/src"] --> D
  Z --> N["native/src"]
  N --> X["xposed/src"]
  N --> L["legacy/src"]
```

## Trying it
No documented commands: install the module via Magisk or KernelSU, then reboot.

## Cost and gotchas
Free. Root and Zygisk mandatory; builds from pull requests may be dangerous.

## What it is not
Not a project distinct from Vector: the README is the same. It does not provide the modules.

## Alternatives
- LSPosed and EdXposed: upstream sources cited in the credits.

## For you
Nothing for a data profile: an Android modification tool with root access.
