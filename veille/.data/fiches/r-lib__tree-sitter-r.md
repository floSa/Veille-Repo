---
schema: 1
depot: r-lib/tree-sitter-r
source_readme_sha: 85df465de66ef915
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# r-lib/tree-sitter-r

> **Grammaire R pour tree-sitter**, pour éditeurs et outils d'analyse de code R.

## Le problème
Analyser du code R de façon incrémentale demande une grammaire formelle.
Des expressions régulières ne suffisent pas.

## Ce que ça fait vraiment
Compile `grammar.js` en parseur C avec un scanner externe.
Produit les types de nœuds et des requêtes de coloration, portées et tags.
Expose le parseur à Rust, Node, Python, Go, Swift et R.
Teste la grammaire sur un corpus.

## Comment c'est branché
```mermaid
flowchart TD
  G["grammar.js"] --> P["src/parser.c"]
  S["src/scanner.c"] --> P
  G --> N["node-types.json"]
  P --> R["bindings/r"]
  P --> PY["bindings/python"]
  Q["queries/highlights.scm"] --> P
```

## Essayer
Aucune commande documentée : paquets R, crate Rust et paquet npm disponibles.

## Coût et pièges
Gratuit. Le paquet npm est encore sous le nom `@davisvaughan/tree-sitter-r`.
En R, il faut aussi le paquet de liaisons tree-sitter.

## Ce que ce n'est pas
Pas un interpréteur ni un linter.
`]]` séparé par des espaces ou des commentaires n'est pas accepté, contrairement à R.

## Alternatives
Aucune citée dans le README.

## Pour toi
Surveiller : utile si tu découpes ou analyses du code R, par exemple pour un RAG sur du code, sinon sans objet.

