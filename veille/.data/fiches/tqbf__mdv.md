---
schema: 1
depot: tqbf/mdv
source_readme_sha: 44c4110dddcef221
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# tqbf/mdv

> **Lecteur Markdown natif pour macOS avec historique, recherche, sommaire et signets.**

## Le problème
Les lecteurs Markdown testés par l'auteur ne proposaient pas de recherche dans le texte.

## Ce que ça fait vraiment
Affiche le Markdown avec swift-markdown-ui, garde l'historique des fichiers consultés, cherche dans le texte, montre un sommaire latéral et des signets. Le code est coloré par tree-sitter et Mermaid est rendu. Écrit avec des assistants de code.

## Comment c'est branché
```mermaid
flowchart TD
  APP["mdvApp.swift"] --> CV["ContentView.swift"]
  CV --> HIST["HistoryManager.swift"]
  HIST --> DB["Database.swift"]
  CV --> CODE["CodeRenderer.swift"]
  CODE --> GRAM["Grammars/"]
  CV --> MER["MermaidRenderer.swift"]
```

## Essayer
```bash
make
```

## Coût et pièges
macOS et les outils de build Apple ; une release est aussi téléchargeable. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un éditeur. Le README présente un projet fait vite, sans engagement de maintenance.

## Alternatives
Aucune nommée : swift-markdown-ui est la brique de rendu, pas un concurrent.

## Pour toi
Ignorer, car c'est un confort de lecture propre au Mac, sans licence pour le réutiliser.

