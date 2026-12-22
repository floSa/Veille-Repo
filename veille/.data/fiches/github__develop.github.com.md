---
schema: 1
depot: github/develop.github.com
source_readme_sha: fe718b65dd8871e8
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, archivé, dernier commit ancien]
verdict: ignorer
---

# github/develop.github.com

> **Ancien site de documentation de l'API GitHub**, abandonné et remplacé par developer.github.com.

## Le problème
Il documentait l'API à ses débuts ; son contenu n'est plus d'actualité.

## Ce que ça fait vraiment
Chaque page d'API est un article Markdown dans _posts/.
Jekyll applique un gabarit avec des styles et scripts partagés.
rake compile et sert le site en local.

## Comment c'est branché
```mermaid
flowchart TD
  rake["Rakefile"] --> cfg["_config.yml"]
  cfg --> lay["_layouts/default.html"]
  p1["_posts/"] --> lay
  lay --> idx["index.html"]
  lay --> js["shared/js"]
```

## Essayer
```bash
gem install jekyll rake
rake
```

## Coût et pièges
Ruby requis. Dépôt archivé, dernier push en 2017.

## Ce que ce n'est pas
Ce n'est pas la documentation actuelle de l'API.
Ce n'est plus supporté par GitHub.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : documentation périmée qui induirait en erreur sur l'API actuelle.

