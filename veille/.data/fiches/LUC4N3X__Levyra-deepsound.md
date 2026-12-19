---
schema: 1
depot: LUC4N3X/Levyra-deepsound
source_readme_sha: d288647ba7d6b4a0
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# LUC4N3X/Levyra-deepsound

> Lecteur de musique pour Android, Android TV, Windows et Linux, qui mêle streaming et fichiers locaux.

## Le problème
Les services de streaming enferment bibliothèque, playlists et historique ; les lecteurs locaux ignorent le streaming et les paroles synchronisées.

## Ce que ça fait vraiment
Une seule bibliothèque pour pistes streamées et fichiers locaux, téléchargements hors ligne avec pochette et paroles intégrées, paroles mot à mot, égaliseur 10 bandes avec profils AutoEQ, sauvegarde locale « Vault », import de playlists Spotify, Apple Music, Deezer, connexion YouTube Music optionnelle. Code Kotlin et Compose Multiplatform. Sans compte, sans pub, sans télémétrie selon le README.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Kotlin Compose Multiplatform] --> B[Media3 ExoPlayer Android]
  A --> C[libVLC Windows Linux]
  A --> D[LevyraExtractor]
  A --> E[Base locale et Vault]
  D --> F[Services tiers de streaming]
  A --> G[LRCLIB BetterLyrics]
```

## Essayer
Aucune commande n'est documentée dans la partie du README fournie : télécharger la version depuis les Releases du dépôt.

## Coût et pièges
Gratuit. Il dépend de services tiers qui peuvent changer ou bloquer l'accès à tout moment. Les sources de flux et de FLAC ne sont pas contrôlées par le projet.

## Ce que ce n'est pas
Pas un service d'hébergement musical. Le README répète que le téléchargement exige d'en avoir le droit ; les outils réseau expérimentaux ne garantissent pas le contournement des blocages.

## Alternatives
Aucune alternative citée dans le README (il s'appuie sur NewPipeExtractor et Metrolist comme références).

## Pour toi
À ignorer : lecteur grand public sans rapport avec data / IA / MLOps, avec en plus un risque juridique selon les sources de flux utilisées.

