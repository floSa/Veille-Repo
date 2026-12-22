---
schema: 1
depot: M2Team/NanaZip
source_readme_sha: 2448c7e1fdd31167
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# M2Team/NanaZip

> **Archiveur Windows moderne** dérivé de 7-Zip, avec intégration à l'explorateur.

## Le problème
7-Zip s'intègre mal aux Windows récents et couvre moins de formats et de protections.

## Ce que ça fait vraiment
Il reprend le moteur 7-Zip et ajoute des codecs (Zstandard, Brotli, LZ4) et de nombreux hachages.
Il lit aussi des images disque et des formats comme SafeTensors et GGUF.
Distribué en MSIX, avec menu contextuel et durcissements de sécurité.

## Comment c'est branché
```mermaid
flowchart TD
  APP["NanaZip.Modern/App.cpp"] --> CORE["NanaZip.Core"]
  CL["NanaZip.UI.Classic"] --> CORE
  COD["NanaZip.Codecs"] --> CT["IArchive.h"]
  CT --> CORE
  K7["K7Base"] --> APP
  APP --> PKG["MSIX package"]
```

## Essayer
Aucune commande documentée : installer depuis le Microsoft Store ou le paquet MSIX des releases.

## Coût et pièges
Gratuit, avec une édition sponsor payante. Windows 10 2004 minimum, x64 ou ARM64.
La version portable perd le menu contextuel.

## Ce que ce n'est pas
Pas un outil multiplateforme ni une bibliothèque de compression.
La variante « Classic » est encore en cours.

## Alternatives
- mcmilk/7-Zip-zstd : si l'on veut rester sur un 7-Zip classique avec codecs en plus.
- myfreeer/7z-build-nsis : pour l'analyse de scripts NSIS.

## Pour toi
Surveiller : pratique sous Windows pour inspecter des fichiers SafeTensors ou GGUF, sans être un outil de travail central.

