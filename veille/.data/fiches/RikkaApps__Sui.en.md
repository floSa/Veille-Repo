# RikkaApps/Sui

> **Magisk module exposing root Java APIs** to Android applications, for their developers.

## The problem
The `su` command returns text, launches a process on each call and covers few Android APIs.

## What it actually does
Provides the Shizuku API to root applications.
Launches a root process and injects itself into SystemServer, SystemUI and Settings.
Adds nothing to `PATH` and installs no management application.
Offers an interactive `rish` shell.

## How it is wired
```mermaid
flowchart TD
  GR["module.gradle"] --> MB["module/build.gradle"]
  MB --> MS["module/src"]
  UI["ui/src"] --> MS
  MS --> TM["template/magisk_module"]
```

## Trying it
```bash
git clone --recurse-submodules
```
Gradle tasks: `:module:assemble`, `:module:push`, `:module:flash`.

## Cost and gotchas
Requires a device rooted with Magisk, and Riru for the non-Zygisk version. Flashing a module carries a risk.
Last push in August 2024.

## What it is not
Not a complete root solution.
Changes nothing for applications that only use `su`.

## Alternatives
- libsu and librootjava: root Java libraries cited in the README.

## For you
Skip: Android system development, unrelated to data or MLOps.
