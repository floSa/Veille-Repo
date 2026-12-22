---
schema: 1
depot: everypolitician/everypolitician-data
source_readme_sha: 30f0a4e8a2d82cf0
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# everypolitician/everypolitician-data

> **Données ouvertes** sur les parlementaires de nombreux pays, pour développeurs et analystes.

## Le problème
Les listes d'élus sont dispersées, dans des formats différents, avec des identifiants non concordants.

## Ce que ça fait vraiment
Stocke un dossier par législature dans `data/`.
Des tâches rake récupèrent les sources, réconcilient les identifiants et produisent Popolo et CSV.
`countries.json` sert de point d'entrée pour les programmes.
Le projet est en pause.

## Comment c'est branché
```mermaid
flowchart TD
  A["rake_build/fetch_sources.rb"] --> B["lib/source/"]
  B --> C["lib/reconciliation/"]
  C --> D["generate_ep_popolo.rb"]
  D --> E["data/"]
  D --> F["generate_final_csvs.rb"]
  E --> G["countries.json"]
```

## Essayer
```bash
bundle exec rake clean default
REBUILD_SOURCE=official bundle exec rake clean default
```

## Coût et pièges
Il faut Ruby et, pour les sources Morph, une clé morph.io dans `MORPH_API_KEY`.
Le README cite le CDN RawGit, et aucune licence n'est déclarée.

## Ce que ce n'est pas
Ce n'est pas une base à jour : le projet est annoncé en pause et le dernier push date de 2023.
Les pull requests de données sont refusées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour une analyse actuelle, car les données sont figées et sans licence affichée ; utile seulement comme exemple de réconciliation d'identifiants.

