---
schema: 1
depot: kksimp/Mac.apk
source_readme_sha: 3a94a4ca24f9ea8a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# kksimp/Mac.apk

> Exécute des applications Android sur Mac Apple Silicon, sans émulateur ni machine virtuelle.

## Le problème
Lancer une application Android sur Mac passe d'ordinaire par un émulateur lourd.

## Ce que ça fait vraiment
Réimplémente l'environnement Android au-dessus de macOS ; chaque application est un processus natif.
Installe les APK et crée un bundle macOS.
Version alpha, compatibilité partielle.

## Comment c'est branché
```mermaid
flowchart TD
  IC["InstallCore.swift"] --> BG["BundleGenerator.swift"]
  BG --> AS["AppStubMain.swift"]
  AS --> RJ["runtime/java"]
  RJ --> RC["runtime/src"]
  RC --> AG["angle-prebuilt"]
  RJ --> SK["skia-prebuilt"]
```

## Essayer
Aucune commande documentée : glisser l'application depuis l'image disque, puis installer le runtime.

## Coût et pièges
Gratuit, AGPL-3.0 avec licence commerciale sur demande. macOS 26.4 ou plus ; un APK s'exécute sans bac à sable avec vos droits.

## Ce que ce n'est pas
Pas un émulateur, et pas compatible avec tous les APK.
Pas de support Intel.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : alpha réservée au Mac, avec un risque de sécurité réel.

