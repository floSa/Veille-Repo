---
schema: 1
depot: Ozz-Modding/FS25_RedTape
source_readme_sha: 2a673d140ae36128
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# Ozz-Modding/FS25_RedTape

> **Mod Farming Simulator 25** ajoutant règlements, programmes d'aide et impôts aux joueurs.

## Le problème
Le jeu simplifie les contraintes administratives d'une exploitation agricole.

## Ce que ça fait vraiment
Trois systèmes : politiques notées en points, programmes facultatifs avec récompenses, impôts sur les bénéfices avec report des pertes.
Des extensions de classes du jeu alimentent un collecteur d'informations.
D'autres mods peuvent enregistrer leurs statistiques financières pour la taxation.

## Comment c'est branché
```mermaid
flowchart TD
  MD["modDesc.xml"] --> RT["src/RedTape.lua"]
  RT --> PS["PolicySystem.lua"]
  RT --> TX["TaxSystem.lua"]
  RT --> SS["SchemeSystem.lua"]
  FE["FarmExtension.lua"] --> IG["InfoGatherer.lua"]
  IG --> PS
  PS --> MR["gui/MenuRedTape.lua"]
```

## Essayer
Aucune commande d'installation documentée. Seul l'appel Lua `RTTaxSystem.registerTaxStatistic` est décrit pour les auteurs de mods.

## Coût et pièges
Il faut Farming Simulator 25. Le README annonce encore un groupe de test et une sortie à venir.

## Ce que ce n'est pas
Ce n'est pas un outil de comptabilité réel.
Sans licence, pas de reprise du code présumée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : mod de jeu en développement, sans valeur pour la data ou l'IA.

