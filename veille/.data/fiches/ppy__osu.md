---
schema: 1
depot: ppy/osu
source_readme_sha: 69f83ff93108a6fc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# ppy/osu

> **Jeu de rythme** gratuit et multiplateforme, nouvelle version dite lazer, pour joueurs et moddeurs.

## Le problème
Le client historique ne permettait pas d'évoluer librement ; celui-ci est ouvert et accueille de nouveaux modes de jeu.

## Ce que ça fait vraiment
On choisit un beatmap, on le joue selon un « ruleset » et on écoute sa musique. Il permet aussi l'édition de beatmaps, la difficulté, le score, les replays et un stockage configurable. Des rulesets personnalisés sont possibles.

## Comment c'est branché
```mermaid
flowchart TD
  D["osu.Desktop Program.cs"] --> B["BeatmapManager.cs"]
  D --> M["MusicController.cs"]
  B --> C["CatchBeatmapConverter.cs"]
  C --> P["CatchPlayfield.cs"]
  P --> J["CatchJudgement.cs"]
  J --> S["CatchScoreProcessor.cs"]
  D --> ST["OsuStorage.cs"]
```

## Essayer
```bash
git clone https://github.com/ppy/osu
cd osu
dotnet run --project osu.Desktop
```

## Coût et pièges
Gratuit. Développer demande le SDK .NET ; des releases existent pour Windows, macOS, Linux, iOS et Android.

## Ce que ce n'est pas
Pas un moteur de jeu générique : la base est le framework osu. Le client stable reste distinct pendant la transition.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car c'est un jeu en C# sans apport pour la data ou l'IA.

