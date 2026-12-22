# 7723mod/NPatch

> A **root-free Xposed framework** that injects modules into an Android application by repackaging it.

## The problem
Xposed modules normally require a rooted phone.

## What it actually does
Grafts a loader and the Vector core into the target APK.
Local mode: modules managed by the NPatch application, without repatching.
Integrated mode: modules embedded in the APK, standalone.

## How it is wired
```mermaid
flowchart TD
  MG["manager/src"] --> PA["patch/src"]
  JAR["jar CLI"] --> PA
  PA --> PL["patch-loader"]
  PA --> ML["meta-loader"]
  ML --> PL
  SH["share/java"] --> PA
```

## Trying it
```bash
java -jar jar-v<verName>-<verCode>-release.jar --manager target.apk
```

## Cost and gotchas
Free. The repackaged APK changes signature: some applications may refuse to work.
Modifying a third-party application may breach its terms of use.

## What it is not
It is not root access or a system modification.
Modules come from third parties and run inside the targeted application.

## Alternatives
None named in the README as a replacement; Xpatch is cited as the source of the fork.

## For you
Skip it, since modifying Android applications has no use in data or MLOps.
