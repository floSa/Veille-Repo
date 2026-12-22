---
schema: 1
depot: typelevel/typelevel.github.com
source_readme_sha: c3e2007abeebca3a
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# typelevel/typelevel.github.com

> **Source du site** typelevel.org, pour les contributeurs de la communauté Scala Typelevel.

## Le problème
Publier articles et annonces demande un site maintenable par contributions.

## Ce que ça fait vraiment
`build.scala` convertit le Markdown en HTML avec Laika, puis le site est publié sur GitHub Pages.
Ajoute flux RSS, recherche Protosearch et rendu KaTeX.

## Comment c'est branché
```mermaid
flowchart TD
  B["build.scala"] --> BL["src/blog"]
  B --> P["src/projects"]
  BL --> T["blog.template.html"]
  P --> TP["src/templates"]
  T --> C["src/main.css"]
  TP --> C
```

## Essayer
```bash
scala build.scala -- serve
scala run build.scala -- serve --port 8080
```

## Coût et pièges
Scala 3.5 et Java 21 ou plus récents.
Aucune licence déclarée.

## Ce que ce n'est pas
Pas un générateur de site réutilisable ni une bibliothèque Typelevel.

## Alternatives
Non documenté.

## Pour toi
À ignorer : contenu de site communautaire, utile seulement pour y publier.

