---
schema: 1
depot: exteraSquad/exteraGram
source_readme_sha: aa94b7f4a12c27b4
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, clé d'API, version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# exteraSquad/exteraGram

> **Client** Telegram tiers pour Android, extensible par des plugins Python.

## Le problème
Le client officiel offre peu de réglages d'interface et aucune extension.

## Ce que ça fait vraiment
Ajoute des plugins Python qui s'accrochent à l'application, avec réglages et SDK.
Propose thèmes Material You, packs d'icônes et de nombreuses options de discussion.
Deux éditions : `full` avec Python et plugins, `lite` sans.

## Comment c'est branché
```mermaid
flowchart TD
  EX["plugins-pysdk/examples"] --> SDK["plugins-pysdk/src"]
  SDK --> TS["TMessagesProj/src"]
  JNI["TMessagesProj/jni"] --> TS
  GR["build.gradle"] --> TS
  TS --> APK["APK full ou lite"]
```

## Essayer
```bash
git clone --recursive --shallow-submodules https://github.com/exteraSquad/exteraGram.git
./gradlew :TMessagesProj:assembleFullArm64Debug
```

## Coût et pièges
Gratuit, mais la compilation exige JDK 17, SDK 36, NDK, Python 3.11, des identifiants Telegram, une clé Maps et une clé de signature.
Les plugins s'accrochent au client : un plugin douteux accède à tes messages.

## Ce que ce n'est pas
Pas le client officiel Telegram.
La version compilée `full` télécharge un analyseur de plugins précompilé depuis GitHub.

## Alternatives
Aucune nommée dans le README hormis le client officiel.

## Pour toi
À ignorer : client de messagerie tiers, à confiance élevée requise, sans usage data.

