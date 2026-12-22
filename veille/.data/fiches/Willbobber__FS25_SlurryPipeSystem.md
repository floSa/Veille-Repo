---
schema: 1
depot: Willbobber/FS25_SlurryPipeSystem
source_readme_sha: 747bdfaef658b2ab
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# Willbobber/FS25_SlurryPipeSystem

> **Mod Farming Simulator 2025** qui remplace le remplissage automatique par des tuyaux et pompes à lisier.

## Le problème
Dans le jeu de base, on remplit une citerne en entrant dans une zone.
Les joueurs qui veulent simuler la plomberie réelle n'ont rien.

## Ce que ça fait vraiment
On branche tuyaux et bras de remplissage, on lance une pompe sur prise de force et on gère pression et sens du flux.
Le lisier s'épaissit, forme une croûte et bouche les rampes s'il n'est pas brassé.
Gère aussi eau, lait, engrais, herbicide et le multijoueur.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["configs/spsConfigManifest.xml"] --> INIT["scripts/init.lua"]
  INIT --> SCR["scripts"]
  CPL["configs/couplerAnimations.xml"] --> SCR
  SCR --> VEH["vehicles"]
  SCR --> PLC["placeables"]
  VEH --> I3D["i3d"]
```

## Essayer
Aucune commande d'installation documentée. Seule commande de console citée :
```bash
spsDebug Info on
```

## Coût et pièges
Il faut Farming Simulator 2025. En multijoueur, utiliser le zip de release : un dossier décompressé ne fonctionne pas.
Aucune licence déclarée, réutilisation du code non accordée.

## Ce que ce n'est pas
Pas une bibliothèque : l'intégration tierce se fait en ajoutant un bloc XML à son propre véhicule.
La voie par manifeste est réservée au mod lui-même.

## Alternatives
Non documenté.

## Pour toi
À ignorer : mod de jeu en Lua, sans lien avec la data ou l'IA.

