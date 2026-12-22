---
schema: 1
depot: r-lib/bit64
source_readme_sha: e0d78d04d06de46f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# r-lib/bit64

> **Paquet R** qui ajoute les vecteurs d'entiers sur 64 bits.

## Le problème
R n'a pas de type entier 64 bits natif, gênant pour les grands identifiants.

## Ce que ça fait vraiment
Définit la classe `integer64`.
Le code R appelle des routines C pour l'arithmétique, le tri et le hachage.

## Comment c'est branché
```mermaid
flowchart TD
  I["R/integer64.R"] --> O["R/ops64.R"]
  I --> H["R/hash64.R"]
  O --> C["src/integer64.c"]
  H --> CH["src/hash64.c"]
  I --> T["tests/testthat"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Nécessite R. Le catalogue n'indique aucune licence : vérifier les métadonnées du paquet.

## Ce que ce n'est pas
Pas un type natif de R : toutes les fonctions ne le gèrent pas forcément.

## Alternatives
Non documenté.

## Pour toi
À ignorer comme sujet de veille : brique R de bas niveau, qui ne compte que si tu lis des identifiants 64 bits sous R.

