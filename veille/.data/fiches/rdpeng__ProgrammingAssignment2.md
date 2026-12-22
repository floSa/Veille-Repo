---
schema: 1
depot: rdpeng/ProgrammingAssignment2
source_readme_sha: 9f1342709410ee98
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# rdpeng/ProgrammingAssignment2

> **Exercice R** d'un cours Coursera sur la mise en cache d'un calcul d'inverse de matrice.

## Le problème
Recalculer l'inverse d'une matrice inchangée dans une boucle gaspille du temps.

## Ce que ça fait vraiment
L'énoncé montre un cache de moyenne avec l'opérateur `<<-`, puis demande d'écrire `makeCacheMatrix` et `cacheSolve`. On soumet son dépôt dupliqué, corrigé par les pairs.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> CM["cachematrix.R"]
  CM --> MK["makeCacheMatrix"]
  CM --> CS["cacheSolve"]
  MK --> CA["cache de l'inverse"]
  CS --> CA
```

## Essayer
Aucune commande documentée ; dupliquer le dépôt puis compléter `cachematrix.R`.

## Coût et pièges
Demande R et un compte GitHub. Le grand nombre d'issues ouvertes vient probablement des étudiants.

## Ce que ce n'est pas
Pas une bibliothèque de cache : un devoir à trous. La popularité ne reflète que le nombre d'inscrits au cours.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : exercice de débutant sur les portées lexicales, sans usage en production.

