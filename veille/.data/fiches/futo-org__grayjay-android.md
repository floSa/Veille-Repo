---
schema: 1
depot: futo-org/grayjay-android
source_readme_sha: db44e19da2aae539
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# futo-org/grayjay-android

> **Lecteur** Android réunissant plusieurs plateformes vidéo via des sources JavaScript installables.

## Le problème
Chaque plateforme impose son application, ses abonnements et ses recommandations.

## Ce que ça fait vraiment
Recherche sur plusieurs sources à la fois, flux d'abonnements, listes, téléchargement hors ligne et diffusion sur grand écran. Les sources sont des plugins communautaires, avec connexion possible.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> AAR["ffmpeg-kit.aar"]
  A --> N["native/adb"]
  A --> P["plugins sources JavaScript"]
  R["build-playstore.sh"] --> A
  S["sign-all-sources.sh"] --> D["deploy-stable.sh"]
```

## Essayer
```bash
git submodule update --init --recursive
```
Puis compiler dans Android Studio.

## Coût et pièges
998 issues ouvertes. Licence non standard à lire avant toute réutilisation ; certaines plateformes exigent un abonnement.

## Ce que ce n'est pas
N'héberge aucune vidéo. Les sources tierces peuvent cesser de fonctionner à tout moment.

## Alternatives
non documenté

## Pour toi
À ignorer : usage de loisir, sans apport pour un travail data ou MLOps.

