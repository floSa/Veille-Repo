# deltazefiro/Amarok-Hider

> **Android app that hides files and apps without encrypting them.**

## The problem
Encrypting large files is slow when you only want to keep them out of sight.

## What it actually does
It hides files by altering their signature or permissions.
It hides apps by disabling them or through Xposed hooks, with Shizuku or Dhizuku without root.
A panic button, quick settings tile, lock and calendar disguise round it off.

## How it is wired
```mermaid
flowchart TD
  BG["build.gradle"] --> AB["app/build.gradle"]
  GW["gradle/wrapper"] --> BG
  AB --> SRC["app/src"]
  PG["app/proguard-rules.pro"] --> SRC
  FL["fastlane/metadata"] -.-> SRC
```

## Trying it
No documented command. The README offers a download and external documentation.

## Cost and gotchas
Free; some features require root or Shizuku.
Back up your data before use, the project is provided without warranty.

## What it is not
Not an encryption tool: the data stays readable to anyone who looks seriously. Do not use it for secrets.

## Alternatives
- aistra0528/Hail: the main reference for hiding apps.

## For you
Skip it for work, since hiding without encrypting protects no sensitive project data.
