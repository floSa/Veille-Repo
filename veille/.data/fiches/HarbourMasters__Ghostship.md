---
schema: 1
depot: HarbourMasters/Ghostship
source_readme_sha: 7e4750218b645e75
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# HarbourMasters/Ghostship

> **Portage de Super Mario 64** sur PC, mobile et consoles, à partir de votre propre ROM.

## Le problème
Le jeu d'origine ne tourne que sur sa console, sans options modernes ni mods.

## Ce que ça fait vraiment
S'appuie sur le code décompilé et convertit une ROM américaine ou japonaise en archive de ressources. Plusieurs moteurs graphiques, mods au format `.o2r`, et versions Windows, Linux, macOS, Switch, Android et Xbox en mode développeur.

## Comment c'est branché
```mermaid
flowchart TD
  EX["extract_assets.py"] --> PT["src/port"]
  GM["src/game"] --> EN["src/engine"]
  GM --> AU["src/audio"]
  GM --> LV["levels"]
  GM --> PT
  PT --> SH["port/shaders"]
```

## Essayer
Aucune commande documentée : télécharger une version publiée, la lancer et choisir sa ROM `.z64`.

## Coût et pièges
Vous devez fournir une ROM, vérifiée par empreinte SHA-1. La licence MIT affichée ne couvre pas les droits sur le jeu.

## Ce que ce n'est pas
Pas un émulateur, et aucune ressource protégée n'est distribuée. La situation juridique de la décompilation n'est pas traitée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : loisir de rétrocompatibilité sans lien avec votre métier.

