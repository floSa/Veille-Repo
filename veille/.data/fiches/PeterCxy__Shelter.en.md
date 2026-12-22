# PeterCxy/Shelter

> **Isolates or duplicates Android applications** using the system's work profile.

## The problem
An intrusive application accesses the same data as the rest of the phone, and you cannot install it twice.

## What it actually does
Installs applications in a work profile, "freezes" them to stop them running, allows two copies.
A service moves files between the two profiles.

## How it is wired
```mermaid
flowchart TD
  SW["SetupWizardActivity"] --> DA["ShelterDeviceAdminReceiver"]
  MA["MainActivity"] --> AL["AppListFragment"]
  AL --> AIDL["IShelterService.aidl"]
  AIDL --> SS["ShelterService"]
  FZ["FreezeService"] --> SS
  FS["FileShuttleService"] --> CD["CrossProfileDocumentsProvider"]
```

## Trying it
No documented command; install through F-Droid.

## Cost and gotchas
Free. Uninstalling requires removing the work profile first; the two F-Droid channels have different signatures.

## What it is not
No safer than the manufacturer's work profile. In maintenance mode: few new features.

## Alternatives
None named in the README.

## For you
Skip for work: a personal privacy tool on the phone.
