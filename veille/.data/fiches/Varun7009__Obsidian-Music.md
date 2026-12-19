---
schema: 1
depot: Varun7009/Obsidian-Music
source_readme_sha: a428c1a3c7200f15
ecrite_le: 2026-12-19
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# Varun7009/Obsidian-Music

> Lecteur de musique Android en Kotlin avec décodage FLAC, paroles synchronisées et traitement audio personnalisé.

## Le problème
Les lecteurs Android courants gèrent mal le FLAC sans perte, les paroles mot à mot et les transitions entre morceaux.

## Ce que ça fait vraiment
Lecture locale et en streaming avec Media3 et libFLAC natif, fondu enchaîné, automix, DSP JadOO. Paroles synchronisées, widgets, minuterie de sommeil, bibliothèque et téléchargements dans Room.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    U["UI Compose"] --> V["ViewModel Hilt"]
    V --> P["Media3 ExoPlayer"]
    P --> F["libFLAC natif"]
    V --> R["Room"]
    V --> N["OkHttp services externes"]
```

## Essayer
```bash
git clone https://github.com/Varun7009/Obsidian-Music.git
cd Obsidian-Music
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## Coût et pièges
Besoin de JDK 17, SDK Android, NDK 27 et CMake. APK hors Play Store. Le streaming dépend de services externes que le README ne nomme pas.

## Ce que ce n'est pas
Pas affilié à YouTube, Google ni Spotify. N'héberge aucun média.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : lecteur audio Android sans lien avec data, IA ou MLOps.

