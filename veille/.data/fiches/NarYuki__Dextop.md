---
schema: 1
depot: NarYuki/Dextop
source_readme_sha: c5518d760d45d468
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# NarYuki/Dextop

> **Une application Android qui crée un bureau sur écran virtuel depuis un téléphone.**

## Le problème
Le mode bureau d'Android varie selon les fabricants et reste souvent absent.

## Ce que ça fait vraiment
Crée des écrans virtuels, dispose des fenêtres et sauvegarde des espaces de travail.
Gère tactile, souris, clavier et manette virtuelle.
Lance des applications Debian 13 sur arm64.
Propose des compagnons Android Auto.

## Comment c'est branché
```mermaid
flowchart TD
  L["lib/app_shell.dart"] --> A["android/app"]
  L --> X["lib/linux"]
  A --> C["android/cardex"]
  A --> H["android/hidden-stubs"]
  X --> T["third_party proot, virglrenderer"]
  Q["test"] --> L
```

## Essayer
```bash
git clone https://github.com/NarYuki/Dextop.git
cd Dextop
flutter pub get
flutter analyze
flutter test
flutter build apk --debug
```

## Coût et pièges
Android 13+ (souvent 14+) ; plusieurs Go libres pour Linux.
Complet surtout sur Samsung DeX, désactivé sur Xiaomi HyperOS.

## Ce que ce n'est pas
Ce n'est pas un bureau fiable sur tout appareil : il repose sur des API Android cachées.

## Alternatives
Aucune nommée comme concurrent dans le README.

## Pour toi
À ignorer pour le travail, car c'est un confort mobile sans usage data ou MLOps.

