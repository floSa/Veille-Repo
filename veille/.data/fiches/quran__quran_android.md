---
schema: 1
depot: quran/quran_android
source_readme_sha: 8d3794eafe8e5ef0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# quran/quran_android

> **Application Android** de lecture du Coran au format Madani, pour ses lecteurs.

## Le problème
Lire, écouter et suivre le texte coranique sur mobile avec traductions.

## Ce que ça fait vraiment
Affiche les pages du Coran, avec audio, traductions et tafsir issus de sources citées.
Signets, synchronisation et téléchargements sont des modules distincts.
Le code se veut aussi une référence pour d'autres développeurs.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> SY["feature/sync"]
  APP --> AB["feature/ayahbookmark"]
  APP --> PM["pages/madani"]
  SY --> DA["common/data"]
  AB --> BK["common/bookmark"]
  APP --> QL["feature/qarilist"]
  QL --> AU["common/audio"]
```

## Essayer
```bash
./gradlew assembleMadaniDebug
```
Ou installer depuis Google Play, IzzyOnDroid ou les Releases.

## Coût et pièges
Gratuit, GPL-3.0. Les données ont leurs propres licences, souvent CC BY-NC-ND.
Les serveurs sont financés par des bénévoles : les auteurs demandent un usage non lucratif.

## Ce que ce n'est pas
Pas un corpus libre de réutilisation.
Pas une application à monétiser.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer en data / IA : les licences des données bloquent un réemploi en corpus sans vérification.

