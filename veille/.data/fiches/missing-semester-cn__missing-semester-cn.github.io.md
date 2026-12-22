---
schema: 1
depot: missing-semester-cn/missing-semester-cn.github.io
source_readme_sha: a122a086bdc52733
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, licence à clauses commerciales]
verdict: surveiller
---

# missing-semester-cn/missing-semester-cn.github.io

> **La traduction chinoise du cours** The Missing Semester, sur les outils du développeur, pour étudiants.

## Le problème
Les cursus informatiques enseignent peu le shell, Git, le débogage ou les éditeurs.
La barrière de l'anglais freine les lecteurs sinophones.

## Ce que ça fait vraiment
Publie un site Jekyll statique avec les leçons des éditions 2019, 2020 et 2026.
Le contenu Markdown est séparé de la présentation (`_layouts`, `_includes`).
L'édition 2026 est en cours : `shipping-code.md` et `version-control.md` restent à traduire.
Vidéos de démonstration et fichiers d'exercice sont dans `static/`.

## Comment c'est branché
```mermaid
flowchart TD
  gem["Gemfile"] --> conf["_config.yml"]
  conf --> y2026["_2026/index.md"]
  conf --> y2020["_2020/index.html"]
  y2026 --> lay["_layouts/default.html"]
  y2020 --> lay
  lay --> inc["_includes/head.html"]
  inc --> css["static/css/main.css"]
```

## Essayer
```bash
bundle install
bundle exec jekyll serve -w
```

## Coût et pièges
Lecture gratuite sur le site ; la construction locale demande Ruby et Bundler.
Contenu sous CC BY-NC-SA 4.0 : pas d'usage commercial, partage à l'identique.

## Ce que ce n'est pas
Ce n'est pas le cours original, qui est en anglais sur un site distinct.
Ce n'est pas une application : seulement des pages statiques.

## Alternatives
Aucune alternative de dépôt nommée dans le README.

## Pour toi
À surveiller seulement si tu formes des sinophones ; sinon la version anglaise du cours est préférable pour rafraîchir shell et Git.

