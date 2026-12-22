# roro2239/Stellar

> **Fork** of Shizuku giving Android applications system APIs via adb or root.

## The problem
Shizuku offers coarse permissions and limited startup.

## What it actually does
Launches a privileged service, manages detailed permissions, can restart at boot with a watchdog process, and remains compatible with Shizuku applications.

## How it is wired
```mermaid
flowchart TD
  M["manager/src"] --> AI["shizuku/aidl"]
  API["api"] --> AI
  SK["shizuku/api"] --> AI
  AI --> SV["server/src"]
  G["settings.gradle"] --> SV
```

## Trying it
No command documented; integration through the JitPack dependency `com.github.roro2239:Stellar-API:latest.release`.

## Cost and gotchas
System access given to third-party applications; the service's survival depends on the phone's settings.

## What it is not
Does not grant root and drops rish and Sui found in Shizuku.

## Alternatives
Shizuku (RikkaApps): the original project.

## For you
Skip it: a high-privilege Android tool, with no data or MLOps use.
