---
schema: 1
depot: suhdonghwi/nuri
source_readme_sha: 7a275e338e8c1863
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# suhdonghwi/nuri

> **Langage de programmation fonctionnel écrit en coréen, implémenté en Haskell.**

## Le problème
Les langages usuels reposent sur l'anglais et sa syntaxe, ce qui éloigne des débutants coréens.

## Ce que ça fait vraiment
Les fonctions sont des verbes ou adjectifs ; les particules coréennes permettent de réordonner les arguments. Application partielle, constantes seulement. Le code est compilé en instructions Haneul.

## Comment c'est branché
```mermaid
flowchart TD
  MA["app/Main.hs"] --> PA["Nuri/Parse.hs"]
  PA --> EX["Parse/Expr.hs"]
  PA --> ST["Parse/Stmt.hs"]
  EX --> CE["Codegen/Expr.hs"]
  ST --> CS["Codegen/Stmt.hs"]
  CE --> HB["Haneul/Builder.hs"]
  CS --> HB
  HB --> SE["Haneul/Serial.hs"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à un essai en ligne.

## Coût et pièges
Gratuit. Langage non stabilisé, sans version officielle ; documentation 0.2.1 en coréen.

## Ce que ce n'est pas
Pas un langage de production. Aucun écosystème de bibliothèques décrit.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : curiosité linguistique, intéressante seulement pour l'étude de compilateurs.

