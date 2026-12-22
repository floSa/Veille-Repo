---
schema: 1
depot: fcitx5-android/fcitx5-android
source_readme_sha: bfc0662bbb827093
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# fcitx5-android/fcitx5-android

> **Méthode de saisie** Fcitx5 portée sur Android, pour écrire notamment en chinois ou japonais.

## Le problème
Les claviers Android propriétaires posent des questions de vie privée et limitent les moteurs de saisie.

## Ce que ça fait vraiment
Clavier virtuel avec candidats, presse-papiers, thèmes, emoji et symboles.
Moteurs ajoutés par plugins APK : rime, anthy, chewing, hangul.
Fenêtre de candidats avec clavier physique.

## Comment c'est branché
```mermaid
flowchart TD
  UI["app/src"] --> L5["lib/fcitx5"]
  L5 --> C["lib/common"]
  L5 --> I["lib/libime"]
  R["plugin/rime"] --> PB["lib/plugin-base"]
  H["plugin/hangul"] --> PB
  PB --> C
```

## Essayer
```bash
git clone git@github.com:fcitx5-android/fcitx5-android.git
git submodule update --init --recursive
./gradlew installDebug
```
Des APK sont publiés sur GitHub, F-Droid et Google Play.

## Coût et pièges
Gratuit, LGPL-2.1. La signature Google Play diffère des autres : pas de mise à niveau croisée. Compilation avec SDK et NDK Android.

## Ce que ce n'est pas
La disposition du clavier n'est pas encore personnalisable.
Le presse-papiers ne gère que le texte brut.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer sauf si tu saisis des langues asiatiques sur Android : aucun usage data.

