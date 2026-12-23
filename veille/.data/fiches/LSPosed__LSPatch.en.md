# LSPosed/LSPatch

> **Rootless version** of LSPosed that injects the Xposed API into an Android APK.

## The problem
Xposed modules usually assume a rooted device.
Without root, the target app itself has to be modified.

## What it actually does
The tool repackages an APK by inserting dex code and native libraries into it.
At launch, the injected loaders activate the modules.
It is used as a jar or through an Android manager app. The code also contains a signature bypass (`SigBypass.java`).

## How it is wired
```mermaid
flowchart TD
  M[manager Patcher.kt] --> L[patch LSPatch.java]
  L --> A[apkzlib]
  L --> C[PatchConfig.java]
  L --> ML[meta-loader]
  ML --> PL[patch-loader]
  PL --> J[patch_loader.cpp]
```

## Trying it
```bash
java -jar lspatch.jar
```

## Cost and gotchas
Free, with a Java environment required. The repository is archived, with no updates since the end of 2023.
A repackaged app loses its original signature and may breach its terms of use.

## What it is not
Not root: the effect is limited to patched apps.
Not a maintained project, so compatibility with recent Android versions is not ensured.

## Alternatives
- LSPosed/LSPosed: the original framework, preferable on an already rooted device.

## For you
Skip: a tool for modifying Android apps, archived and with no data, AI or MLOps use.
