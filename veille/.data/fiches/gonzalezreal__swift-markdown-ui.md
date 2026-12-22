---
schema: 1
depot: gonzalezreal/swift-markdown-ui
source_readme_sha: 18329596de6afdcb
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# gonzalezreal/swift-markdown-ui

> Bibliothèque SwiftUI qui affiche et stylise du Markdown dans les applications Apple.

## Le problème
Le rendu Markdown natif de SwiftUI couvre mal tableaux, listes de tâches et blocs de code. Les styliser demande beaucoup de code.

## Ce que ça fait vraiment
Une vue `Markdown` rend une chaîne compatible GitHub Flavored Markdown : titres, listes, images, tableaux, citations. Le contenu peut aussi se composer avec un langage dédié et se pré-analyser. Des thèmes intégrés ou personnalisés règlent les styles de texte et de bloc.

## Comment c'est branché
```mermaid
flowchart TD
  P["Package.swift"] --> S["Sources/MarkdownUI"]
  D["Documentation.docc"] --> S
  T["Tests/MarkdownUITests"] --> S
  E["Examples/Demo"] --> S
  I[".spi.yml"] --> P
```

## Essayer
Aucune commande shell : on ajoute la dépendance Swift `https://github.com/gonzalezreal/swift-markdown-ui` à partir de la version 2.0.2.

## Coût et pièges
macOS 12 ou iOS 15 minimum ; les tableaux demandent macOS 13 ou iOS 16. Bibliothèque en mode maintenance.

## Ce que ce n'est pas
Ce n'est plus là que se fait le développement nouveau. Ce n'est pas un éditeur Markdown.

## Alternatives
- Textual : successeur désigné par l'auteur pour tout nouveau projet.

## Pour toi
À ignorer : interface Apple en maintenance, et même un développeur Swift est renvoyé vers Textual.

