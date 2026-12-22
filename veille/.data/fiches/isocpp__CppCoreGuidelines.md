---
schema: 1
depot: isocpp/CppCoreGuidelines
source_readme_sha: ba448a3087491e02
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# isocpp/CppCoreGuidelines

> **Les règles de bonnes pratiques du C++ moderne, pilotées par Bjarne Stroustrup.**

## Le problème
C++ permet beaucoup d'écritures dangereuses : fuites, erreurs de typage, concurrence mal gérée.

## Ce que ça fait vraiment
Un grand document Markdown énonce des règles sur les interfaces, les ressources, la mémoire et la concurrence, pour C++11 et plus.
Elles sont conçues pour être vérifiées par des outils d'analyse et introduites progressivement.
Une bibliothèque de support (GSL) les accompagne.

## Comment c'est branché
```mermaid
flowchart TD
  CG["CppCoreGuidelines.md"] --> SPL["md-split.py"]
  SPL --> HUN["hunspell"]
  RK["remark"] --> CG
  CG --> LY["_layouts/default.html"]
  GSL["docs/gsl-intro.md"] --> CG
```

## Essayer
Aucune commande documentée : on lit le document.

## Coût et pièges
Gratuit. La version pour la lecture en ligne est intégrée à la main et peut retarder sur la branche principale.

## Ce que ce n'est pas
Pas un guide de style : noms et indentation sont secondaires.
Pas un tutoriel d'apprentissage du C++.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller comme référence si tu écris des noyaux ou des extensions C++ pour de l'inférence ; inutile sinon.

