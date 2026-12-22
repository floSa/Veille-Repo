---
schema: 1
depot: LiYanan2004/MarkdownView
source_readme_sha: 87f9c4ffbefc371a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# LiYanan2004/MarkdownView

> **Rendu Markdown en SwiftUI**, avec flux progressif et formules, pour applications Apple.

## Le problème
Afficher proprement du Markdown qui arrive au fil de l'eau, comme une réponse de modèle, demande du travail.

## Ce que ça fait vraiment
Il analyse avec swift-markdown, conforme CommonMark, et rend en vues natives.
Il gère le flux incrémental, le LaTeX, les images SVG et la sélection de texte.
Les rendus d'images, de liens et de directives sont remplaçables.

## Comment c'est branché
```mermaid
flowchart TD
  PS["Package.swift"] --> SRC["Sources/MarkdownView"]
  SRC --> MR["MarkdownReader.swift"]
  SRC --> MT["MarkdownText.swift"]
  SRC --> TC["MarkdownTableOfContentReader.swift"]
  EA["ExamplesApp.swift"] --> CV["ContentView.swift"]
  CV --> SRC
```

## Essayer
Aucune commande shell. Dépendance Swift Package Manager :
```bash
.package(url: "https://github.com/LiYanan2004/MarkdownView.git", branch: "main")
```

## Coût et pièges
Gratuit, MIT. iOS 16 ou macOS 13 minimum ; formules et sélection limitées à iOS et macOS.

## Ce que ce n'est pas
Ce n'est pas un éditeur Markdown.
Ce n'est pas utilisable hors des plateformes Apple.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu développes un client Apple pour un LLM, seul cas où le rendu en flux sert.

