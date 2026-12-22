# ReVanced/revanced-manager

> Android **application** that applies ReVanced patches to installable applications.

## The problem
Modifying the behavior of an Android application requires reverse engineering skills.

## What it actually does
Downloads applications, selects and applies patches through ReVanced Patcher.
Manages patches, signing, themes and updates.
Presents itself as the successor to Vanced.

## How it is wired
```mermaid
flowchart TD
  M["main.dart"] --> V["Views"]
  V --> VM["ViewModels"]
  VM --> S["Services"]
  S --> P["ReVanced Patcher"]
  S --> G["API GitHub"]
  M --> A["MainActivity.kt"]
```

## Trying it
No command documented: download from revanced.app/download or Releases, then follow the documentation.

## Cost and gotchas
Free, GPL-3.0. Modifying an application may violate its terms of use.

## What it is not
Not an app store, nor a development tool.
Patched applications are re-signed.

## Alternatives
None named in the README.

## For you
No link with data and a contractual risk on modified applications: leave it aside.
