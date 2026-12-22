---
schema: 1
depot: limboemu/limbo
source_readme_sha: 6199f18e64339643
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# limboemu/limbo

> Émulateur QEMU pour Android couvrant les architectures x86, ARM, PowerPC et Sparc.

## Le problème
Exécuter un système conçu pour une autre architecture depuis un appareil Android demande un émulateur.

## Ce que ça fait vraiment
Porte QEMU sur Android pour x86, ARM, PowerPC et Sparc, en 32 et 64 bits pour les deux premiers.
Une bibliothèque commune contient l'essentiel du code.
Chaque architecture a son dossier avec sa configuration de build.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle"] --> BG["build.gradle"]
  BG --> LIB["limbo-android-lib"]
  LIB --> X86["limbo-android-x86"]
  LIB --> ARM["limbo-android-arm"]
  LIB --> PPC["limbo-android-ppc"]
  LIB --> SPA["limbo-android-sparc"]
```

## Essayer
Aucune commande documentée : le README renvoie à `README.developers` et à un site pour les APK.

## Coût et pièges
Gratuit. Les APK et guides sont sur un site externe.
Dernière mise à jour en 2024.

## Ce que ce n'est pas
Pas une machine virtuelle accélérée garantie : le README ne dit rien des performances.
Il ne fournit pas de système invité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : émulation sur mobile, peu active et sans usage data ou IA.

