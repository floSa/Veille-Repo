---
schema: 1
depot: sudheerj/javascript-interview-questions
source_readme_sha: 3582201a723be581
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# sudheerj/javascript-interview-questions

> **Questions et réponses d'entretien** JavaScript avec exercices de code, pour candidats développeurs.

## Le problème
Réviser JavaScript avant un entretien demande de rassembler notions et exemples éparpillés.

## Ce que ça fait vraiment
Le README liste des questions avec réponses et extraits : prototypes, fermetures, égalité, currying, fonctions pures.
Des fichiers dans `coding-exercise` proposent des exercices sur la boucle d'événements, les promesses, debounce et throttle.
Un script régénère le sommaire.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["package.json"] --> TOC["scripts/toc.mjs"]
  TOC --> R["README.md"]
  R --> E["eventloop-order.js"]
  R --> C["closure-counter.js"]
  R --> D["debounce.js"]
```

## Essayer
Aucune commande documentée : on lit le README.

## Coût et pièges
Gratuit, mais le README met en avant des cours et plateformes partenaires.
Sans licence déclarée, la réutilisation du contenu n'est pas autorisée par défaut.

## Ce que ce n'est pas
Pas un cours progressif ni une référence du langage.
Certaines affirmations simplifient ; vérifier sur la spécification.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : révision d'entretien JavaScript, loin d'un profil data, IA ou MLOps.

