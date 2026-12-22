---
schema: 1
depot: scummvm/scummvm
source_readme_sha: 94b871636b05ea0b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# scummvm/scummvm

> **Interpréteur pour rejouer des jeux d'aventure et de rôle classiques sur appareils actuels.**

## Le problème
Les exécutables d'anciens jeux ne tournent plus sur les systèmes récents.
Les données du jeu, elles, restent exploitables.

## Ce que ça fait vraiment
Il remplace l'exécutable d'origine par un moteur propre à chaque jeu.
Les moteurs partagent un noyau graphique, audio et image.
Une couche de backends adapte le tout à chaque système, avec un lanceur graphique.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["configure"] --> eng["engines/"]
  eng --> com["common/"]
  eng --> gfx["graphics/"]
  eng --> aud["audio/"]
  gfx --> bk["backends/"]
  aud --> bk
  bk --> plt["backends/platform/"]
```

## Essayer
Aucune commande documentée : télécharger ScummVM, puis « Add game » sur le dossier des données.

## Coût et pièges
Gratuit, sous GPL-3.0 ; les données des jeux ne sont pas fournies.
Seuls les jeux listés comme compatibles sont garantis jouables.

## Ce que ce n'est pas
Ce n'est pas un émulateur de machine.
Ce n'est pas une boutique de jeux.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour le travail : excellent logiciel de loisir, sans usage en data / IA.

