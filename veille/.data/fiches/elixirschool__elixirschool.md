---
schema: 1
depot: elixirschool/elixirschool
source_readme_sha: 062a2fa5438c7aba
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# elixirschool/elixirschool

> **Leçons traduites pour apprendre le langage Elixir**, pour développeurs débutants ou confirmés.

## Le problème
Apprendre Elixir dans sa langue demande un parcours structuré et tenu à jour.

## Ce que ça fait vraiment
Héberge les leçons et articles du site ElixirSchool.com en Markdown.
Un script compare les versions pour repérer les traductions en retard.
Le code du site vit dans un autre dépôt.

## Comment c'est branché
```mermaid
flowchart TD
  EN["lessons/en/"] --> PT["lessons/pt/"]
  EN --> ZH["lessons/zh-hans/"]
  VR["bin/version_report.exs"] --> EN
  VR --> PT
  PO["posts/"] --> C["CONTRIBUTING.md"]
```

## Essayer
```bash
elixir bin/version_report.exs
elixir bin/version_report.exs --lang ja,es
```

## Coût et pièges
Gratuit, lisible en ligne. Elixir n'est nécessaire que pour le script ; certaines traductions peuvent être en retard.

## Ce que ce n'est pas
Pas le site exécutable : voir le dépôt school_house.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer tant qu'Elixir n'est pas dans ta pile : il pèse peu en data et en IA.

