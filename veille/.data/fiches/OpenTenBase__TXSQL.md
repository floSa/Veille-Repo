---
schema: 1
depot: OpenTenBase/TXSQL
source_readme_sha: f6b0dc84efb634f6
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# OpenTenBase/TXSQL

> **Branche de MySQL 8.0.30** de Tencent Cloud, orientée transactions et usages d'entreprise.

## Le problème
Sur de grosses tables, les changements de schéma et les suppressions perturbent la production. La concurrence sur les mêmes lignes ralentit les validations.

## Ce que ça fait vraiment
D'après le README, il ajoute le changement de colonne en ligne, la suppression asynchrone de grandes tables et le DDL parallèle. Il propose aussi chiffrement et compression transparents de colonnes, et un flashback par undo. Les gains annoncés ne sont pas étayés par une mesure publiée ici.

## Comment c'est branché
```mermaid
flowchart TD
  client["client/"] --> router["router/src"]
  router --> sql["sql/"]
  sql --> par["sql/parallel_execution"]
  sql --> inno["storage/innobase"]
  repl["plugin/group_replication"] --> sql
  test["mysql-test/suite"] --> sql
```

## Essayer
```bash
sh build.sh
```

## Coût et pièges
Compilation depuis les sources avec gcc 10 ou plus récent. La licence n'est pas identifiée par GitHub, à lire avant usage.

## Ce que ce n'est pas
Ce n'est pas un MySQL managé ni une base analytique : c'est un serveur à compiler et à exploiter soi-même.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : compiler et maintenir un MySQL dérivé ne se justifie pas pour des besoins data ordinaires.

