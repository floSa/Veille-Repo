---
schema: 1
depot: berichan/ACNHMobileSpawner
source_readme_sha: 78407a37d1017d8e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# berichan/ACNHMobileSpawner

> **Outil Unity** pour modifier en direct une partie d'Animal Crossing New Horizons sur Switch.

## Le problème
Modifier une sauvegarde oblige à arrêter le jeu et à passer par un PC.

## Ce que ça fait vraiment
Injecte des objets, change miles, clochettes, villageois et cours des navets.
Permet de placer des objets sur la carte, de figer des valeurs, de créer des téléportations et d'éditer la RAM en hexadécimal.
Communique avec la console par sys-botbase ou USB-Botbase. Basé sur NHSE.

## Comment c'est branché
```mermaid
flowchart TD
  SLN["ACNHMS_Source.slnx"] --> PS["ProjectSettings"]
  SLN --> PK["Packages/manifest.json"]
  UP["UnityUSBPlugin"] --> SLN
  RD["README.md"] --> SLN
  LIC["LICENSE"] --> RD
```

## Essayer
Aucune commande dans le README. Des versions compilées sont fournies pour Windows, Android, macOS et iOS.

## Coût et pièges
Demande une Switch avec firmware personnalisé, au risque de bannissement et de perte de garantie. Utilisation à tes risques.

## Ce que ce n'est pas
Ne fonctionne pas sur console non modifiée. Les objets internes peuvent gâcher la partie d'autres joueurs en ligne. Les versions iOS ne sont pas testées.

## Alternatives
- NHSE : l'éditeur de sauvegarde dont le projet s'inspire.

## Pour toi
Ignorer : triche de jeu vidéo sur console modifiée, sans rapport avec ton métier.

