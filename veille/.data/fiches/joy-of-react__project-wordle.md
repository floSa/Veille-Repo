---
schema: 1
depot: joy-of-react/project-wordle
source_readme_sha: 43e0cbe562feb1c3
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# joy-of-react/project-wordle

> **Exercice guidé** pour reconstruire Wordle en React, destiné aux élèves du cours Joy of React.

## Le problème
Apprendre React sans projet concret laisse les notions abstraites.
Cet énoncé les applique à un jeu connu.

## Ce que ça fait vraiment
Fournit un squelette Parcel et cinq exercices : saisie, liste, grille, logique, fin de partie.
Livre une fonction `checkGuess` qui classe chaque lettre.
Propose des objectifs bonus : clavier visuel et bouton de redémarrage.

## Comment c'est branché
```mermaid
flowchart TD
  IH["public/index.html"] --> IJ["src/index.js"]
  IJ --> AP["App.js"]
  AP --> GM["Game.js"]
  GM --> DT["src/data.js"]
  GM --> GH["src/game-helpers.js"]
```

## Essayer
Aucune commande littérale dans le README : lancement local avec Node et NPM, voir ses instructions de développement.

## Coût et pièges
Node requis. Les vidéos de solution et le cours sont sur la plateforme de l'auteur.
Dépôt figé depuis 2024.

## Ce que ce n'est pas
Pas un jeu terminé : l'élève complète le code.
Pas un modèle d'application React pour la production.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : exercice de front pour débutant, utile seulement si tu veux apprendre React.

