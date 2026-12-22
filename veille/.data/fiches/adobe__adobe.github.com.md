---
schema: 1
depot: adobe/adobe.github.com
source_readme_sha: eed57f868deefbe2
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# adobe/adobe.github.com

> **Page d'accueil** open source d'Adobe, pour parcourir et filtrer ses dépôts GitHub.

## Le problème
Les dépôts d'une grande organisation sont dispersés. La liste brute de GitHub se filtre mal par langage, popularité ou activité.

## Ce que ça fait vraiment
Un site AngularJS affiche les dépôts Adobe avec recherche, tri et graphiques (dc.js, D3).
Les données viennent de fichiers `data/*.json`, agrégés par un serveur Node qui interroge l'API GitHub.
La mise en forme repose sur Foundation et des feuilles Sass compilées. L'hébergement est GitHub Pages.

## Comment c'est branché
```mermaid
flowchart TD
  S["data/server.json"] --> JS["js/script.js"]
  F["data/featured.json"] --> JS
  O["data/org.json"] --> JS
  JS --> I["index.html"]
  I --> P["views/project.html"]
  I --> ST["views/stats.html"]
  SC["stylesheets/sass/app.scss"] --> I
```

## Essayer
```bash
npm i -g local-web-server
ws
```
Le site répond ensuite sur `http://localhost:8000/`.

## Coût et pièges
Gratuit, Node suffit. Dernier push en août 2024 et pile AngularJS datée.

## Ce que ce n'est pas
Ni un outil de veille générique ni un produit réutilisable clé en main : il est centré sur les dépôts d'Adobe. La licence MIT permet de le reprendre, mais il faudra réadapter les données.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer pour un profil data / IA : c'est la vitrine d'une organisation sur une pile ancienne, sans apport pour tes pipelines.

