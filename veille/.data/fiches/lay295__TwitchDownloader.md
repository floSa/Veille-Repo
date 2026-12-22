---
schema: 1
depot: lay295/TwitchDownloader
source_readme_sha: e91eec572f267d41
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# lay295/TwitchDownloader

> Télécharge VOD, clips et chats Twitch et rend le chat en vidéo.

## Le problème
Archiver une diffusion avec son chat n'est pas proposé simplement.

## Ce que ça fait vraiment
Télécharge VOD et clips ; exporte le chat en JSON, HTML ou texte.
Rend le chat en vidéo avec émoticônes BTTV, FFZ et 7TV.
Interface WPF sous Windows et CLI multiplateforme sur une bibliothèque commune.

## Comment c'est branché
```mermaid
flowchart TD
  PR["Program.cs"] --> MD["DownloadVideo.cs"]
  PR --> MC["RenderChat.cs"]
  MW["MainWindow.xaml"] --> VD["VideoDownloader.cs"]
  MD --> VD
  MC --> CR["ChatRenderer.cs"]
  VD --> TH["TwitchHelper.cs"]
  CD["ChatDownloader.cs"] --> TH
```

## Essayer
```bash
./TwitchDownloaderCLI ffmpeg --download
./TwitchDownloaderCLI videodownload --id <vod-id-here> -o out.mp4
```

## Coût et pièges
Gratuit, MIT, FFmpeg requis. Compiler demande le SDK .NET 10 ; respecter droits d'auteur et conditions de Twitch reste à votre charge.

## Ce que ce n'est pas
Pas d'interface graphique officielle sous Linux ni macOS.
Pas un outil d'analyse du chat.

## Alternatives
- twitch-downloader-gui : interface Linux autour de la CLI.

## Pour toi
À surveiller : l'export JSON des chats peut servir de corpus, sous réserve des conditions d'usage.

