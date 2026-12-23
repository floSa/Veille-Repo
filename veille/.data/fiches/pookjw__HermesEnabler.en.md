# pookjw/HermesEnabler

> **Apple Watch app** that modifies MobileGestalt system values, for informed owners.

## The problem
Some internal watchOS settings, stored in MobileGestalt, are not exposed to the user.
The README does not say which feature is enabled.

## What it actually does
The `HermesEnabler2` watch app modifies MobileGestalt values from plist files, after backing up the original state.
The companion iPhone app receives these backups through WatchConnectivity and displays them.
The `Research/` folder documents the method and recovery.
Supported versions: watchOS 27.0 to 27.3 beta 1 only.

## How it is wired
```mermaid
flowchart TD
  APP["HermesEnabler2App.swift"] --> MODEL["ContentModel.swift"]
  MODEL --> CORE["BQCore.m"]
  CORE --> PLIST["MGDefaults.plist"]
  MODEL --> BACK["BackupView.swift"]
  BACK --> WC["WatchConnectivityManager.swift"]
  WC --> IOS["HermesCompanionApp.swift"]
  IOS --> HIST["BackupHistoryView.swift"]
```

## Trying it
No documented command. The README suggests installing the IPA from the Releases with Sideloadly, or opening `HermesEnabler2.xcodeproj` in Xcode and running it on the watch.

## Cost and gotchas
You need an iPhone, a compatible Apple Watch and an Apple ID. Keep the same bundle identifier at each update.
Restore the MobileGestalt backup before deleting the app. Use at your own risk.

## What it is not
Not an App Store app or a tool supported by Apple.
Not compatible with versions outside the announced range.
Modifying system values can go wrong: the backup is the only documented safety net.

## Alternatives
None named in the README.

## For you
Skip: a system hack tied to a precise watchOS range, with no connection at all to data, AI or MLOps.
