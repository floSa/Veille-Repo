---
schema: 1
depot: swiftlang/swift-book
source_readme_sha: 77adc363abd17894
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# swiftlang/swift-book

> **Source du livre** officiel du langage Swift, rédigé en Markdown et construit avec DocC.

## Le problème
Il faut une référence à jour du langage, et un endroit où proposer des corrections.

## Ce que ça fait vraiment
Contient le texte du livre sous `TSPL.docc` : visite guidée, guide du langage et manuel de référence. Des scripts extraient la grammaire, vérifient le contenu et publient.

## Comment c'est branché
```mermaid
flowchart TD
  A["TSPL.docc"] --> B["GuidedTour"]
  A --> C["LanguageGuide"]
  A --> D["ReferenceManual"]
  D --> E["extract_grammar.awk"]
  A --> F["publish-book"]
```

## Essayer
```bash
docc preview TSPL.docc
xcrun docc preview TSPL.docc
```

## Coût et pièges
DocC vient d'une toolchain Swift ou de Xcode (seconde commande dans ce cas).

## Ce que ce n'est pas
Pas le compilateur ni des exemples d'application. Pour lire le livre, le site docs.swift.org suffit.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : documentation d'un langage Apple, hors du champ data et MLOps.

