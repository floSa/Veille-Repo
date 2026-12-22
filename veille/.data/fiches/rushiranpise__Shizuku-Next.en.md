# rushiranpise/Shizuku-Next

> Fork of Shizuku that gives Android applications access to system APIs via ADB or root.

## The problem
Many Android settings require rights that ordinary applications do not have. Without a privileged relay, you must root or type ADB commands by hand.

## What it actually does
The manager pairs wireless debugging and starts a privileged server, which serves authorized applications. It adds automatic restart, per-app firewall, shell, logs and file explorer. Experimental ADB modules are supported. The Shizuku package name is kept for compatibility.

## How it is wired
```mermaid
flowchart TD
  b["AdbPairingClient.kt"] --> a["AdbStarter.kt"]
  c["WatchdogService.kt"] --> a
  a --> i["starter.cpp"]
  i --> h["ServiceStarter.java"]
  h --> e["ShizukuService.java"]
  e --> f["ShizukuClientManager.java"]
  e --> k["FirewallApi.kt"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/rushiranpise/Shizuku-Next.git
cd Shizuku-Next
./gradlew :manager:assembleDebug
```

## Cost and gotchas
Android 7 minimum, 11 for wireless debugging. The signing key differs: you must uninstall Shizuku before installing this fork.

## What it is not
It is not root: the rights depend on the startup mode. Some features depend on the device or remain experimental. Install only trusted modules.

## Alternatives
- RikkaApps/Shizuku: the original application, if the fork adds nothing to your use.

## For you
Skip it: it is an Android phone administration tool, unrelated to data or MLOps.
