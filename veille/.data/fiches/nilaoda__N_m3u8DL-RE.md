---
schema: 1
depot: nilaoda/N_m3u8DL-RE
source_readme_sha: 1b08e0bd0804166f
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# nilaoda/N_m3u8DL-RE

> **Téléchargeur en ligne de commande de flux DASH, HLS et MSS, en direct ou à la demande.**

## Le problème
Un flux segmenté exige de lire le manifeste, récupérer des centaines de fragments puis les fusionner.
Le direct complique encore la chose.

## Ce que ça fait vraiment
Analyse le manifeste, filtre les pistes par regex, télécharge en parallèle avec reprises, puis fusionne et multiplexe.
Enregistre le direct avec rattrapage, gère les sous-titres et déchiffre avec des clés fournies par l'utilisateur.
Fichier de configuration et complétion PowerShell.

## Comment c'est branché
```mermaid
flowchart TD
  PG["Program.cs"] --> EX["StreamExtractor.cs"]
  EX --> HLS["HLSExtractor.cs"]
  EX --> DASH["DASHExtractor2.cs"]
  EX --> DM["DownloadManager"]
  DM --> DL["Downloader"]
  DM --> CR["Crypto"]
  DM --> UT["Util merge et mux"]
  UT --> BIN["ffmpeg et mkvmerge"]
```

## Essayer
```bash
N_m3u8DL-RE "https://example.com/video.m3u8" --cookies "cookies.txt"
N_m3u8DL-RE channels.m3u --live-record-limit 00:03:00
N_m3u8DL-RE doctor
```

## Coût et pièges
FFmpeg, mkvmerge ou mp4decrypt à fournir selon l'usage.
Ne télécharger que des contenus pour lesquels tu as des droits ; l'auteur décline toute responsabilité.

## Ce que ce n'est pas
Pas un outil qui trouve les clés de déchiffrement ni une interface graphique.
Documentation principale en chinois, version anglaise à part.

## Alternatives
Aucune citée dans le README.

## Pour toi
Pratique pour constituer un corpus audio ou vidéo légal à transcrire ; aucun rôle sinon dans une chaîne MLOps.

