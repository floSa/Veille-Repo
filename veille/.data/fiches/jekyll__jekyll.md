---
schema: 1
depot: jekyll/jekyll
source_readme_sha: d79252963502ed5c
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# jekyll/jekyll

> **Un générateur de sites statiques à partir de Markdown et de gabarits Liquid.**

## Le problème
Un CMS avec base de données est lourd pour un blog ou une documentation.

## Ce que ça fait vraiment
Il lit contenu, données et gabarits, convertit le Markdown, applique Liquid et écrit un site complet.
Un serveur local sert le résultat avec rechargement.
Des extensions ajoutent balises et générateurs ; il est le moteur de GitHub Pages.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["exe/jekyll"] --> CONF["configuration.rb"]
  CONF --> PL["plugin_manager.rb"]
  PL --> RD["readers/"]
  RD --> CV["converters/markdown.rb"]
  CV --> LQ["liquid_renderer.rb"]
  LQ --> PUB["publisher.rb"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie à l'installation de la gemme.

## Coût et pièges
Gratuit. Il faut un environnement Ruby et RubyGems.

## Ce que ce n'est pas
Pas un CMS avec interface d'administration, ni un serveur d'application : la sortie est du HTML statique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : un générateur de documentation en Python s'intègre mieux à un projet data, sauf si tu maintiens déjà un site GitHub Pages.

