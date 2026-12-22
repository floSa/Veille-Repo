---
schema: 1
depot: llvm/clangd-www
source_readme_sha: 3c91c22326c45f6f
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [matière insuffisante]
verdict: ignorer
---

# llvm/clangd-www

> **Sources du site clangd.llvm.org**, pour les utilisateurs et contributeurs du serveur de langage C++.

## Le problème
L'installation et les fonctions de clangd doivent être documentées à un endroit modifiable.
Sinon les guides divergent d'un éditeur à l'autre.

## Ce que ça fait vraiment
Site Jekyll publié par GitHub Pages à chaque push.
Pages d'installation, de fonctionnalités et de conception, dont l'indexation et les threads.
La navigation est définie dans navigation.yml.

## Comment c'est branché
```mermaid
flowchart TD
  CONF["_config.yml"] --> LAY["_layouts/default.html"]
  NAV["_data/navigation.yml"] --> LAY
  LAY --> INS["installation.md"]
  LAY --> FEA["features.md"]
  LAY --> DIDX["design/indexing.md"]
```

## Essayer
```bash
apt-get install rubygems ruby-dev # or similar
gem install github-pages
jekyll serve
```

## Coût et pièges
Ruby nécessaire seulement pour prévisualiser la mise en page ; l'aperçu Markdown de GitHub suffit sinon.

## Ce que ce n'est pas
Ce n'est pas le code de clangd.
Ce n'est pas un gabarit à réutiliser.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement pour corriger la documentation de clangd, hors du champ data et ML.

