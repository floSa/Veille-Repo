---
schema: 1
depot: mhogomchungu/media-downloader
source_readme_sha: 02062140f12e9c4d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# mhogomchungu/media-downloader

> **Interface graphique** Qt pour yt-dlp, gallery-dl, aria2c et autres outils de téléchargement.

## Le problème
Les outils de téléchargement de médias s'utilisent en ligne de commande, ce qui rebute pour les lots et les listes de lecture.

## Ce que ça fait vraiment
Pilote des outils en ligne de commande, yt-dlp par défaut, ajoutés comme extensions.
Propose des préréglages, des téléchargements simultanés, par lots et de listes de lecture.
Gère des abonnements à des listes.
Interface traduite en plusieurs langues.

## Comment c'est branché
```mermaid
flowchart TD
  WIN["src/mainwindow.cpp"] --> BAS["basicdownloader.cpp"]
  WIN --> BAT["batchdownloader.cpp"]
  BAS --> ENG["src/engines.cpp"]
  BAT --> ENG
  JSON["extensions/yt-dlp.json"] --> ENG
  ENG --> YT["engines/yt-dlp.cpp"]
  ENG --> ARIA["engines/aria2c.cpp"]
```

## Essayer
```bash
git clone https://github.com/mhogomchungu/media-downloader && cd media-downloader
chmod +x build_linux.sh
./build_linux.sh
```

## Coût et pièges
Gratuit. Un accès internet est requis au premier lancement pour récupérer yt-dlp. Trop de téléchargements simultanés peut te faire bannir. Des antivirus Windows le signalent, et les paquets macOS ne sont pas notarisés.

## Ce que ce n'est pas
Ce n'est pas un moteur de téléchargement : tout le travail est fait par les outils pilotés. Le droit d'utiliser les contenus reste à ta charge.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : pour constituer un jeu de données, appeler yt-dlp dans un script se reproduit mieux qu'une interface graphique.

