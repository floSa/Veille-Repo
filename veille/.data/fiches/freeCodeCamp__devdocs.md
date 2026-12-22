---
schema: 1
depot: freeCodeCamp/devdocs
source_readme_sha: cce1d53e12bb157c
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: adopter
---

# freeCodeCamp/devdocs

> **Navigateur de documentations d'API** réunies dans une interface web avec recherche instantanée.

## Le problème
On jongle entre des dizaines de sites de documentation aux mises en page et recherches différentes.

## Ce que ça fait vraiment
Un aspirateur en Ruby nettoie des documentations tierces et produit pages et index JSON.
Une application JavaScript les affiche, avec recherche, mode hors ligne et raccourcis clavier.
Une version hébergée existe sur devdocs.io.

## Comment c'est branché
```mermaid
flowchart TD
  U["url_scraper.rb"] --> S["scraper.rb"]
  F["file_scraper.rb"] --> S
  S --> M["manifest.rb"]
  S --> D["documentation générée"]
  D --> W["app.rb"]
  W --> C["app.js"]
  C --> Q["searcher.js"]
```

## Essayer
```bash
docker run --name devdocs -d -p 9292:9292 ghcr.io/freecodecamp/devdocs:latest
```

## Coût et pièges
Gratuit. En installation manuelle : Ruby 4.0.7, libcurl et bsdtar. La mise à jour passe par `git pull` et le retéléchargement des docs.

## Ce que ce n'est pas
Ni un guide de programmation ni un moteur plein texte : seules les références d'API sont indexées. L'équipe cherche des mainteneurs.

## Alternatives
Aucun concurrent nommé ; le README liste des intégrations (Emacs, Vim, VS Code).

## Pour toi
À adopter : la version en ligne suffit pour consulter Python et les bibliothèques courantes, même hors connexion.

