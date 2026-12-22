---
schema: 1
depot: bvschaik/julius
source_readme_sha: 206657b0d5883053
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# bvschaik/julius

> Réimplémentation libre de Caesar III, pour y jouer sur les plateformes actuelles.

## Le problème
Le jeu d'origine tourne mal ou pas du tout sur les systèmes récents.

## Ce que ça fait vraiment
Reproduit la logique du jeu, bugs compris, avec sauvegardes compatibles.
Ajoute écran large, mode fenêtré et confort.
Fonctionne sur Windows, Linux, macOS, Vita, Switch, Android et navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  WIN["src/window"] --> CITY["src/city"]
  WID["src/widget"] --> MAP["src/map"]
  CITY --> BLD["src/building"]
  CITY --> MAP
  CM["CMakeLists.txt"] --> EXT["ext"]
  TST["test"] --> CITY
```

## Essayer
Aucune commande documentée dans le README : télécharger la version de ta plateforme.

## Coût et pièges
Logiciel gratuit, mais les fichiers de Caesar III sont à acheter (GOG, Steam ou CD), corrigés en 1.0.1.0.
Le dossier de données doit être accessible en écriture.

## Ce que ce n'est pas
Pas un jeu autonome et aucun changement de gameplay.
Les bugs d'origine sont conservés volontairement.

## Alternatives
Augustus, fork qui ajoute des changements de gameplay, au prix de sauvegardes non rétrocompatibles.

## Pour toi
À ignorer : projet de jeu, sans rapport avec la data ou l'IA.

