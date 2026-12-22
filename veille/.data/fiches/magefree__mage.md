---
schema: 1
depot: magefree/mage
source_readme_sha: 89b967fe79cca087
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# magefree/mage

> Moteur de Magic: The Gathering avec application des règles, contre joueurs ou IA.

## Le problème
Jouer à Magic en ligne en faisant respecter des règles complexes sans arbitre est difficile.

## Ce que ça fait vraiment
Client et serveur Java : plus de 32 000 cartes, parties jusqu'à 10 joueurs, drafts et tournois, IA, éditeur de decks.
Les règles et les informations cachées sont appliquées côté serveur.
Environ 9 000 tests unitaires annoncés.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["Mage.Client"] --> COM["Mage.Common"]
  SRV["Mage.Server"] --> COM
  SRV --> PLG["Mage.Server.Plugins"]
  PLG --> AI["Mage.Player.AI"]
  SETS["Mage.Sets"] --> MG["Mage (règles)"]
  TST["Mage.Tests"] --> SETS
```

## Essayer
Aucune commande documentée : télécharger sur https://xmage.today/ et suivre les instructions.

## Coût et pièges
Java 8 ou plus. Pour jouer contre l'IA, lancer aussi le serveur local ; augmenter la mémoire (`-Xmx3000m`) en cas de saccades.

## Ce que ce n'est pas
Pas un produit officiel de l'éditeur du jeu (non affirmé par le README).
Pas une bibliothèque de recherche en IA de jeu prête à l'emploi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : un jeu, intéressant seulement si tu cherches un environnement de règles complexes pour expérimenter des agents.

