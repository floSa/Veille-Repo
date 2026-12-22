---
schema: 1
depot: keitaoouchi/MarkdownView
source_readme_sha: 54c03a87baab6a58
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

# keitaoouchi/MarkdownView

> **Rendu Markdown pour iOS** basé sur WKWebView, pour développeurs UIKit ou SwiftUI.

## Le problème
Afficher du Markdown riche avec code coloré dans une application iOS demande de l'assemblage.

## Ce que ça fait vraiment
Convertit le Markdown en HTML avec markdown-it et highlight.js.
Mode sombre, CSS personnalisé, plugins comme KaTeX.
Remonte hauteur et liens vers Swift ; pool de web views.

## Comment c'est branché
```mermaid
flowchart TD
  MU["MarkdownUI.swift"] --> MV["MarkdownView.swift"]
  MV --> WF["MarkdownWebViewPool.swift"]
  WF --> SB["MarkdownScriptBuilder.swift"]
  SB --> ST["styled.html"]
  ST --> EB["MarkdownEventBridge.swift"]
  EB --> MV
  BM["build.mjs"] --> ST
```

## Essayer
Aucune commande shell : ajouter via Swift Package Manager `https://github.com/keitaoouchi/MarkdownView.git`, à partir de 2.1.0.

## Coût et pièges
iOS 16 et Swift 6 minimum. Chaque vue repose sur une WKWebView, plus lourde qu'un rendu natif.

## Ce que ce n'est pas
Pas un rendu Markdown natif.
Pas un éditeur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : brique iOS, utile seulement pour une application mobile affichant des réponses de modèles.

