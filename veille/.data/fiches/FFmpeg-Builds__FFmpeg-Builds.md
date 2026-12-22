---
schema: 1
depot: FFmpeg-Builds/FFmpeg-Builds
source_readme_sha: 4f6f817fd57c5524
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# FFmpeg-Builds/FFmpeg-Builds

> **Binaires statiques FFmpeg** quotidiens pour Windows et Linux, avec scripts de compilation Docker.

## Le problème
Les paquets FFmpeg des distributions sont souvent anciens ou privés de certains codecs.

## Ce que ça fait vraiment
Publie chaque jour des builds de la branche principale et des branches de version.
Variantes `gpl`, `lgpl`, `nonfree` et partagées, avec options comme `debug` ou `lto`.
Chaque dépendance a son script dans `scripts.d`, exécuté dans l'ordre.

## Comment c'est branché
```mermaid
flowchart TD
  MI["makeimage.sh"] --> BS["build.sh"]
  BS --> VAR["variants/"]
  BS --> ADD["addins/"]
  BS --> RS["util/run_stage.sh"]
  RS --> SC["scripts.d/"]
  SC --> PAT["patches/"]
```

## Essayer
```bash
./makeimage.sh target variant
./build.sh target variant
```
Remplacer `target` et `variant`, par exemple `linux64` et `gpl`.

## Coût et pièges
Binaires gratuits ; compiler exige bash et Docker. Linux : glibc 2.28 minimum.
Les variantes `gpl` et `nonfree` contraignent la redistribution, quelle que soit la licence MIT des scripts.

## Ce que ce n'est pas
Pas le projet FFmpeg lui-même. Les builds quotidiens ne sont gardés que 14 jours.
Même README que BtbN/FFmpeg-Builds.

## Alternatives
BtbN/FFmpeg-Builds : même contenu sous le compte d'origine apparent, à préférer après vérification.

## Pour toi
À surveiller plutôt que d'en dépendre : pour du prétraitement vidéo, vérifie d'abord quelle adresse fait référence.

