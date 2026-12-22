---
schema: 1
depot: fahrez182/AxManager
source_readme_sha: d2a4f0566561d8fc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# fahrez182/AxManager

> **Gestionnaire Android** offrant des droits shell ou root à des applications et des plugins.

## Le problème
Sans root, les réglages et actions système avancés restent hors de portée des applications.

## Ce que ça fait vraiment
Il lance un serveur en droits `shell` (débogage sans fil, ordinateur, OTG) ou `root`.
Plugins façon Magisk avec interface web, droits par application liés au certificat de signature.
API compatible Shizuku, console et éditeur des réglages système.

## Comment c'est branché
```mermaid
flowchart TD
  M["manager/src"] --> A["api"]
  A --> S["server/src"]
  ADB["adb/src"] --> S
  R["reignite/src"] --> S
  P["plugins/build.py"] --> T["plugins/test_function"]
  S --> T
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/fahrez182/AxManager.git
cd AxManager
./gradlew :manager:assembleDebug
adb install manager/build/outputs/apk/debug/manager-debug.apk
```

## Coût et pièges
Android 8 minimum, 11 pour le débogage sans fil. Accorder des droits privilégiés à des apps ou plugins est un risque réel.

## Ce que ce n'est pas
Pas un outil de root. Les applications de l'API Axeron antérieures à la version 3.0 ne se connectent plus.

## Alternatives
- Shizuku : point de départ cité, plus établi comme référence d'API.

## Pour toi
À ignorer : bidouille Android, sans apport pour la data ou le MLOps.

