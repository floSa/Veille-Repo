---
schema: 1
depot: ahXN00/OwnTV
source_readme_sha: bb9ab874848d66ad
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# ahXN00/OwnTV

> **Lecteur IPTV** natif pour Android TV, alimenté par vos propres sources.

## Le problème
Les lecteurs IPTV pour téléviseur sont souvent peu pratiques à la télécommande et lents avec de grosses listes.

## Ce que ça fait vraiment
Lit Xtream, M3U et Stalker avec deux moteurs (libmpv et ExoPlayer), guide des programmes, rattrapage, enregistrement, mosaïque de quatre chaînes, profils, métadonnées TMDB. Le cœur vit dans une bibliothèque séparée, OwnTV_Core.

## Comment c'est branché
```mermaid
flowchart TD
  G["gradle/libs.versions.toml"] --> B["app/build.gradle.kts"]
  B --> A["app/src - Kotlin Compose"]
  BP["baselineprofile"] --> A
  TI["tools/i18n"] --> A
  X["extras/worker"] --> A
```

## Essayer
```bash
git clone https://github.com/ahXN00/OwnTV.git
./gradlew assembleDebug
```

## Coût et pièges
Gratuit, mais il faut un abonnement ou une liste à vous ; OpenSubtitles demande un compte avec quotas. Android 8 minimum.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de chaînes, et il n'est pas destiné aux téléphones. Le respect des droits sur les flux ajoutés vous incombe.

## Alternatives
Aucune comparée ; le projet cite seulement ses dépôts compagnons OwnTV Mobile et OwnTV Core.

## Pour toi
À ignorer : application de salon sans intérêt pour un travail data ou IA.

