---
schema: 1
depot: github/markup
source_readme_sha: 409b48844ee16298
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# github/markup

> **Gem Ruby** qui convertit les formats de balisage en HTML, première étape du rendu GitHub.

## Le problème
Un dépôt mélange Markdown, reStructuredText, AsciiDoc et autres formats.
Il faut choisir le bon moteur pour chacun.

## Ce que ça fait vraiment
Sélectionne la bibliothèque selon l'extension et convertit en HTML.
Délègue à des gems (commonmarker, asciidoctor, org-ruby) ou à des commandes externes comme rest2html avec docutils.
Couvre aussi Textile, RDoc, Creole, MediaWiki et Pod.

## Comment c'est branché
```mermaid
flowchart TD
  BN["bin/github-markup"] --> MK["markup.rb"]
  MK --> MS["markups.rb"]
  MS --> GI["gem_implementation.rb"]
  MS --> CI["command_implementation.rb"]
  MS --> MD["markdown.rb"]
  CI --> RS["rest2html"]
```

## Essayer
```bash
gem install github-markup
```

## Coût et pièges
Gratuit. Besoin réel : Ruby, plus le gem ou le paquet propre à chaque format.
La bibliothèque n'assainit pas le HTML : à faire impérativement en aval.

## Ce que ce n'est pas
Pas le rendu GitHub complet : coloration, emoji et assainissement se font ailleurs.
Sans assainissement, l'afficher tel quel expose à l'injection de scripts.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer dans un projet Python : n'a d'intérêt que pour reproduire le rendu multi-format en Ruby.

