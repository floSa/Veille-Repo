---
schema: 1
depot: frankmcsherry/blog
source_readme_sha: ef67bfc4772dcaf1
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée]
verdict: surveiller
---

# frankmcsherry/blog

> **Blog** de Frank McSherry sur le flux de données, Datalog, les bases et la confidentialité différentielle.

## Le problème
Les idées derrière le calcul incrémental et le passage à l'échelle sont dispersées dans des articles arides.

## Ce que ça fait vraiment
Rassemble des billets Markdown datés, de 2014 à 2026.
Sujets : Timely et Differential Dataflow, Materialize, Datalog, stockage en colonnes, COST, confidentialité différentielle.
Le README sert de table des matières chronologique inversée.

## Comment c'est branché
Schéma simplifié d'après la structure du dépôt.
```mermaid
flowchart TD
  A["README.md"] --> B["posts/2014-12-15.md"]
  A --> C["posts/2017-03-01.md"]
  A --> E["posts/2020-06-06.md"]
  A --> H["posts/2025-12-03.md"]
  A --> K["posts/2026-03-19.md"]
```

## Essayer
Aucune commande documentée. Lire les billets depuis le README.

## Coût et pièges
Gratuit. L'auteur prévient que les billets les plus anciens peuvent être périmés.
Aucune licence déclarée : ne pas réutiliser textes ou code sans accord.

## Ce que ce n'est pas
Ni un cours structuré ni une bibliothèque.
Plusieurs billets portent sur Materialize, entreprise de l'auteur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : lecture solide pour un profil data qui veut comprendre le calcul incrémental et le vrai coût du distribué.

