---
schema: 1
depot: LSPosed/LSPatch
source_readme_sha: ab79619346cef7d3
ecrite_le: 2026-12-23
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, archivé, dernier commit ancien]
verdict: ignorer
---

# LSPosed/LSPatch

> **Version sans root** de LSPosed qui injecte l'API Xposed dans un APK Android.

## Le problème
Les modules Xposed supposent d'ordinaire un appareil rooté.
Sans root, il faut modifier l'application visée elle-même.

## Ce que ça fait vraiment
L'outil reconditionne un APK en y insérant du code dex et des bibliothèques natives.
Au lancement, les chargeurs injectés activent les modules.
Il s'utilise en jar ou par une application de gestion Android. Le code contient aussi un contournement de signature (`SigBypass.java`).

## Comment c'est branché
```mermaid
flowchart TD
  M[manager Patcher.kt] --> L[patch LSPatch.java]
  L --> A[apkzlib]
  L --> C[PatchConfig.java]
  L --> ML[meta-loader]
  ML --> PL[patch-loader]
  PL --> J[patch_loader.cpp]
```

## Essayer
```bash
java -jar lspatch.jar
```

## Coût et pièges
Gratuit, avec un environnement Java requis. Le dépôt est archivé, sans mise à jour depuis fin 2023.
Une application repackagée perd sa signature d'origine et peut enfreindre ses conditions d'usage.

## Ce que ce n'est pas
Pas un root : l'effet se limite aux applications patchées.
Pas un projet maintenu, donc la compatibilité avec les Android récents n'est pas assurée.

## Alternatives
- LSPosed/LSPosed : le framework d'origine, à préférer sur un appareil déjà rooté.

## Pour toi
Ignorer : outil de modification d'applications Android, archivé et sans usage data, IA ou MLOps.

