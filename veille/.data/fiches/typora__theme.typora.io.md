---
schema: 1
depot: typora/theme.typora.io
source_readme_sha: 992e06a3943d8cac
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# typora/theme.typora.io

> **Annuaire** des thèmes de l'éditeur Markdown Typora, pour ses utilisateurs et créateurs.

## Le problème
Les thèmes sont dispersés chez leurs auteurs et difficiles à comparer.

## Ce que ça fait vraiment
Site Jekyll listant les thèmes avec vignettes.
Une contribution ajoute une fiche dans `_posts` et une image 250x200, puis une pull request.

## Comment c'est branché
```mermaid
flowchart TD
  CF["_config.yml"] --> LH["_layouts/home.html"]
  PT["_posts/theme"] --> LT["_layouts/theme.html"]
  MD["media/thumbnails"] --> LT
  LT --> LH
  PD["_posts/doc"] --> LP["_layouts/post.html"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Le README cite une licence GNU mais le catalogue n'en détecte aucune : à vérifier auprès des auteurs.

## Ce que ce n'est pas
Pas l'éditeur Typora ni un thème à lui seul.

## Alternatives
Non documenté.

## Pour toi
À ignorer : utile seulement pour changer l'apparence de Typora.

