---
schema: 1
depot: mariadb-corporation/mariadb-docs
source_readme_sha: 22c81a16882ebef5
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# mariadb-corporation/mariadb-docs

> **Sources de la documentation MariaDB**, publiée en ligne, pour utilisateurs et contributeurs.

## Le problème
La documentation de plusieurs produits doit rester cohérente et corrigeable.
Sans sources ouvertes, signaler une erreur est laborieux.

## Ce que ça fait vraiment
Range des fichiers Markdown par produit : serveur, MaxScale, ColumnStore, Galera, connecteurs, cloud.
Chaque dossier a son SUMMARY.md comme table des matières.
Les notes de version sont regroupées à part.

## Comment c'est branché
```mermaid
flowchart TD
  REL["release-notes"] --> SERVER["server"]
  GAL["galera-cluster"] --> SERVER
  SERVER --> SUM["SUMMARY.md"]
  MAXS["maxscale"] --> SUM
  CONN["connectors"] --> SUM
  CLOUD["mariadb-cloud"] --> SERVER
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Lecture gratuite sur mariadb.com/docs. Aucune licence déclarée d'après le catalogue.

## Ce que ce n'est pas
Ce n'est pas le code de MariaDB.
Ce n'est pas un projet à installer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer comme dépôt : consulte le site publié si tu exploites MariaDB, les sources n'ajoutent rien.

