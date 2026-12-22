---
schema: 1
depot: nilaoda/N_m3u8DL-CLI
source_readme_sha: 065ea0146a554235
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# nilaoda/N_m3u8DL-CLI

> **Téléchargeur m3u8** en ligne de commande pour Windows, en phase de maintenance.

## Le problème
Récupérer un flux HLS segmenté, parfois chiffré, puis le recoller à la main est pénible.

## Ce que ça fait vraiment
Il analyse la playlist, télécharge les segments en parallèle et les déchiffre en AES-128.
FFmpeg ou une fusion binaire produit du mp4 ou du ts.
Il reprend les téléchargements et enregistre le direct en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  PG["Program.cs"] --> PA["Parser.cs"]
  PA --> DM["DownloadManager.cs"]
  DM --> DW["Downloader.cs"]
  DW --> DC["Decrypter.cs"]
  DM --> FF["FFmpeg.cs"]
  DM --> HL["HLSLiveDownloader.cs"]
```

## Essayer
Aucune commande d'installation documentée. Usage indiqué :
```bash
N_m3u8DL-CLI <URL|JSON|FILE> [OPTIONS]
```

## Coût et pièges
Gratuit, basé sur .NET Framework, donc sans portabilité. Vérifier le droit de télécharger les contenus.

## Ce que ce n'est pas
Il ne déchiffre ni Youku ni le « balloon cloud ».
Ce n'est plus la version qui évolue.

## Alternatives
- nilaoda/N_m3u8DL-RE : successeur multiplateforme, à préférer pour toute nouvelle utilisation.

## Pour toi
Ignorer : outil vidéo en maintenance, remplacé par son successeur et hors de ton périmètre.

