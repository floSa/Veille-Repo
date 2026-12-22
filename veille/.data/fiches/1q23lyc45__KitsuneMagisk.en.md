# 1q23lyc45/KitsuneMagisk

> **Archived fork of Magisk, a root access manager for Android devices.**

## The problem
Managing root on an Android device requires patching the boot image. This fork offered a variant.

## What it actually does
`build.py` drives Gradle to compile the app, the native code and the stub. `tools/` and `scripts/` are used for boot patching. The README is now only a discontinuation notice: no commits, no review, no version to come.

## How it is wired
```mermaid
flowchart TD
  BPY["build.py"] --> GRD["build.gradle.kts"]
  GRD --> APP["app/src"]
  GRD --> NAT["native/src"]
  GRD --> STUB["stub/src"]
  SHD["app/shared"] --> APP
  SCR["scripts/"] --> NAT
```

## Trying it
No command documented in the README.

## Cost and gotchas
No security fixes promised, on software that acts at root level. The author calls closed or obfuscated variants counterfeits, which may contain malware.

## What it is not
Not the original Magisk, nor a maintained project. The code remains reusable under GPL-3.0 or later.

## Alternatives
None named in the README.

## For you
Skip, because an archived root tool is a security risk and brings nothing to data or AI work.
