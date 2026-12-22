---
schema: 1
depot: aleksey-hoffman/sigma-file-manager
source_readme_sha: 4718df8fc77b2fcf
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# aleksey-hoffman/sigma-file-manager

> **Explorateur de fichiers de bureau** avec recherche rapide, onglets et extensions.

## Le problème
L'explorateur système gère mal la recherche tolérante aux fautes, les vues scindées et le partage local.

## Ce que ça fait vraiment
Recherche globale corrigeant fautes et ordre des mots.
Onglets, vue scindée, étiquettes, aperçu rapide et archives zip.
Partage sur le réseau local avec QR code et FTP ; emplacements réseau en alpha.
Extensions depuis une place de marché intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src main.ts"] --> MODS["src modules"]
  MODS --> COMP["src components"]
  MODS --> STO["src stores"]
  MODS --> RS["src-tauri src"]
  API["packages api"] --> MODS
  E2E["e2e-webdriver"] --> MAIN
```

## Essayer
```bash
winget install sfm
flatpak install ./Sigma-File-Manager-*-linux.flatpak
sudo snap install sigma-file-manager --edge
```

## Coût et pièges
Gratuit. Licence non identifiée par GitHub. Pas de binaire macOS ; la version Windows non signée peut alerter l'antivirus.

## Ce que ce n'est pas
Ce n'est pas un outil serveur ni de synchronisation.
La version Linux portable est expérimentale.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : confort de bureau sans rapport avec un flux de travail data ou MLOps.

