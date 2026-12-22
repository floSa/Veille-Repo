# thejaustin/ShizukuPlus

> **Fork** of Shizuku giving Android apps system APIs via adb or root.

## The problem
Without a privileged process, an Android application cannot use reserved system APIs.

## What it actually does
Launches a privileged server (adb, root or Device Owner) that authorized applications use. Adds fork-specific APIs, grouped permission management, an activity log and a `su` bridge.

## How it is wired
```mermaid
flowchart TD
  MG["manager/src"] --> SV["server/src"]
  SV --> AP["app-process/src"]
  SV --> CP["compat/src"]
  SV --> DH["dhizuku-compat/src"]
  SH["shell/src et starter/src"] --> SV
  CP --> CM["common/src"]
```

## Trying it
No command documented: install the APK from the Releases, then start the service via adb, wireless debugging or root.

## Cost and gotchas
System access granted to third-party applications, with possible device identity spoofing. Stable versions are slow to arrive.

## What it is not
It is not a root. adb mode does not give access to `/data/data/`.

## Alternatives
thedjchi/Shizuku: the base of the fork.
Shizuku (RikkaApps): the original project.

## For you
Skip it: a high-privilege Android customization tool, unrelated to data or MLOps.
