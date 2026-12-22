---
schema: 1
depot: ByteByteGoHq/system-design-101
source_readme_sha: 23b7cf98fbe6b465
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dernier commit ancien, matière insuffisante]
verdict: surveiller
---

# ByteByteGoHq/system-design-101

> **Guides visuels** de conception de systèmes, en langage simple, pour ingénieurs et candidats.

## Le problème
Comprendre comment les grands systèmes fonctionnent demande de lire des documents longs et dispersés.

## Ce que ça fait vraiment
Un index par thème renvoie vers des guides illustrés stockés en Markdown.
Les guides sont rangés sous `data/guides`, les catégories sous `data/categories`.
Aucune application : on lit.

## Comment c'est branché
```mermaid
flowchart TD
  reader(("Reader")) --> readme["README.md"]
  readme --> categories["data/categories"]
  categories --> guides["data/guides"]
  script["Script de génération du README"] --> readme
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit à lire. La licence n'est pas identifiée par GitHub : vérifier avant de reprendre un schéma. Dernier push en avril 2025.

## Ce que ce n'est pas
Pas des implémentations ni des mesures de performance. Les guides sont des vues d'ensemble, pas des références détaillées.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Utile pour se remettre en tête un cache ou une file de messages avant de concevoir un service d'inférence ; consultation ponctuelle.

