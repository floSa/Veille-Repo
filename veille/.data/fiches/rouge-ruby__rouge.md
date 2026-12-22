---
schema: 1
depot: rouge-ruby/rouge
source_readme_sha: 62329a16f0b51c5a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# rouge-ruby/rouge

> Colorateur syntaxique écrit en Ruby, désormais développé sur Codeberg.

## Le problème
Afficher du code source coloré dans un site ou un terminal demande un analyseur par langage.

## Ce que ça fait vraiment
Un analyseur de langage découpe le code en jetons, qu'un formateur met en forme.
S'utilise comme bibliothèque ou par la commande `rougify`.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["bin/rougify"] --> MCLI["rouge/cli.rb"]
  MCLI --> API["lib/rouge.rb"]
  API --> LEX["analyseurs de langages"]
  LEX --> FMT["formatter.rb"]
  SPEC["spec/lexers"] --> LEX
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit ; le besoin réel est un environnement Ruby.
Le dépôt GitHub n'est plus le lieu des tickets ni des PR.

## Ce que ce n'est pas
Pas le dépôt de référence : le projet a déménagé sur Codeberg.
Le README ne décrit ni fonctions ni installation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer ici : suivre Codeberg si ta documentation en dépend.

