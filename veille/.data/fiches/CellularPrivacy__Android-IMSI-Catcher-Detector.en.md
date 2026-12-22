# CellularPrivacy/Android-IMSI-Catcher-Detector

> **Android app** that attempts to detect fake IMSI-catcher cell towers, for exposed people.

## The problem
A fake cell tower can locate or intercept a phone without leaving any visible trace.

## What it actually does
Checks the consistency of towers, LAC/Cell identifiers and neighboring cells.
Monitors signal strength, detects silent SMS and femtocells.
A service stores the measurements with Realm and shows them on a map.

## How it is wired
```mermaid
flowchart TD
  main["MainActivity.java"] --> svc["AimsicdService.java"]
  svc --> cell["CellTracker.java"]
  svc --> sig["SignalStrengthTracker.java"]
  cell --> ril["RilExecutor.java"]
  cell --> data["DefaultDataTransaction.java"]
  data --> realm["RealmHelper.java"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, GPL-3.0. The README announces an upcoming restart with a slimmed-down version: the current state is uncertain.

## What it is not
Protects neither calls, nor data, nor SMS, and encrypts nothing.
Detection is heuristic: an alert, or its absence, proves nothing.

## Alternatives
None named in the README.

## For you
Skip it: a mobile privacy topic, a project awaiting a restart, nothing to reuse for an AI profile.
