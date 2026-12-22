---
schema: 1
depot: FreeCAD/FreeCAD-library
source_readme_sha: aa560c49ce3b9b4d
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# FreeCAD/FreeCAD-library

> **Bibliothèque** communautaire de pièces 3D à insérer dans les modèles FreeCAD.

## Le problème
Redessiner vis, roulements ou composants courants à chaque projet fait perdre du temps.

## Ce que ça fait vraiment
Range des pièces par famille (mécanique, électronique, architecture, robots) en FCStd, STEP et parfois STL.
Une macro ouvre un navigateur dans FreeCAD et insère la pièce d'un double clic.
La même macro aide à partager ses modèles par git.

## Comment c'est branché
```mermaid
flowchart TD
  BI["build_index.py"] --> IX["index.html"]
  PK["package.xml"] --> PL["PartsLibrary.FCMacro"]
  PL --> MP["Mechanical Parts"]
  PL --> EP["Electronics Parts"]
  PL --> AR["Architectural Parts"]
```

## Essayer
Aucune commande documentée. Installer `parts_library` depuis le gestionnaire d'extensions de FreeCAD.

## Coût et pièges
Gratuit mais environ 5 Go à télécharger.
Le README place les pièces sous CC-BY 3.0 : créditer l'auteur de chaque pièce, retrouvé dans les commits.

## Ce que ce n'est pas
Pas une partie officielle de FreeCAD.
La qualité et les dimensions des pièces ne sont pas garanties.

## Alternatives
- Outil Library de l'extension BIM : accès en ligne expérimental, sans téléchargement.

## Pour toi
À ignorer : ressources de CAO, utiles seulement pour de la conception mécanique ou de l'impression 3D.

