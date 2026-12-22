---
schema: 1
depot: PapirusDevelopmentTeam/papirus-icon-theme
source_readme_sha: 8941da7d50326632
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# PapirusDevelopmentTeam/papirus-icon-theme

> **Thème d'icônes SVG pour bureaux Linux, en versions de base, sombre et claire.**

## Le problème
Les bureaux Linux mêlent des icônes d'origines et de styles disparates.

## Ce que ça fait vraiment
Fournit un large jeu d'icônes SVG basé sur Paper, avec prise en charge des couleurs KDE, des couleurs de dossiers et des icônes de zone de notification via Hardcode-Tray. Distribué dans de nombreuses distributions.

## Comment c'est branché
```mermaid
flowchart TD
  work["tools/work"] --> clean["_clean_attrs.sed"]
  clean --> base["Papirus"]
  base --> dark["Papirus-Dark"]
  base --> mk["Makefile"]
  dark --> mk
  mk --> sys["Dossier d'icônes"]
  inst["install.sh"] --> sys
```

## Essayer
```bash
sudo add-apt-repository ppa:papirus/papirus
sudo apt-get update
sudo apt-get install papirus-icon-theme
```

## Coût et pièges
Gratuit, GPL-3.0. Le script d'installation alternatif s'exécute directement depuis le réseau. Certaines applications imposent leurs icônes et demandent un correctif.

## Ce que ce n'est pas
Pas un thème complet de bureau, et pas pris en charge pour les applications Windows via Wine.

## Alternatives
- Paper Icon Set : le jeu dont il est dérivé.

## Pour toi
À ignorer en veille : pure affaire d'apparence du poste de travail.

