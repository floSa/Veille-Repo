---
schema: 1
depot: Terminus2049/Terminus2049.github.io
source_readme_sha: ff2f5430b6eb1a2f
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: surveiller
---

# Terminus2049/Terminus2049.github.io

> **Archive d'articles** chinois censurés, publiée en blog Jekyll, pour lecteurs et chercheurs.

## Le problème
Des articles de WeChat ou Weibo disparaissent après censure.

## Ce que ça fait vraiment
Conserve en Markdown les articles supprimés et génère un site avec catégories, flux Atom et index de recherche.
Le diagramme fait état de 614 articles.
Des sites miroirs sont annoncés ; les contributions servent à sauvegarder les pages 404.

## Comment c'est branché
```mermaid
flowchart TD
  POSTS["_posts"] --> LAY["_layouts"]
  CFG["_config.yml"] --> LAY
  LAY --> INC["_includes"]
  POSTS --> ATOM["atom.xml"]
  POSTS --> SEARCH["search.json"]
  POSTS --> IDX["index.html"]
```

## Essayer
```bash
gem install bundler jekyll
gem install jekyll-paginate jekyll-seo-tag jekyll-sitemap
git clone --depth=1 https://github.com/Terminus2049/Terminus2049.github.io.git
cd terminus2049.github.io
jekyll serve
```

## Coût et pièges
Gratuit. La licence MIT couvre le gabarit ; les articles restent à leurs auteurs. Ruby requis pour l'aperçu local.

## Ce que ce n'est pas
Pas un jeu de données propre et libre de droits.
Ne couvre que les contenus censurés, et le dépôt n'a plus bougé depuis 2023.

## Alternatives
Aucun dépôt nommé ; le README cite des sites comme GreatFire ou China Digital Times.

## Pour toi
À garder en réserve pour étudier la censure en NLP, après vérification des droits sur les textes.

