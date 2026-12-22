---
schema: 1
depot: PathOfBuildingCommunity/PathOfBuilding
source_readme_sha: 7190f9d4901531ca
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# PathOfBuildingCommunity/PathOfBuilding

> **Planificateur de personnage hors ligne** pour les joueurs de Path of Exile.

## Le problème
Évaluer à la main l'effet d'un passif, d'un objet ou d'une gemme sur les dégâts est impraticable.

## Ce que ça fait vraiment
Calcule attaque et défense, planifie l'arbre passif, les compétences et les objets, importe des personnages et partage des codes de build. Application Lua avec runtime Windows et mises à jour automatiques.

## Comment c'est branché
```mermaid
flowchart TD
  launch["Launch.lua"] --> main["Main.lua"]
  main --> build["Build.lua"]
  imp["ImportTab.lua"] --> build
  build --> calc["Calcs.lua"]
  calc --> off["CalcOffence.lua"]
  calc --> deff["CalcDefence.lua"]
  build --> items["ItemTools.lua"]
```

## Essayer
Aucune commande documentée : télécharger l'installateur ou le zip portable depuis les Releases.

## Coût et pièges
Gratuit. Les modificateurs non pris en charge apparaissent en rouge : les calculs ne les couvrent pas.

## Ce que ce n'est pas
Pas un outil du jeu officiel ni une application web ; les estimations restent celles d'un modèle.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil de jeu, sans réemploi professionnel.

