---
schema: 1
depot: gonzalezreal/textual
source_readme_sha: 9367cd7c1ad62902
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# gonzalezreal/textual

> **Moteur de texte enrichi** pour SwiftUI, avec Markdown, destiné aux développeurs d'applications Apple.

## Le problème
Le `Text` de SwiftUI gère mal les documents structurés, les images en ligne et le code coloré.

## Ce que ça fait vraiment
Deux vues, `InlineText` et `StructuredText`, affichent du texte en ligne ou des blocs : titres, listes, tableaux, code coloré, formules, emojis, images animées. La sélection et les styles sont personnalisables. D'autres formats se branchent par le protocole `MarkupParser`. Successeur de MarkdownUI.

## Comment c'est branché
```mermaid
flowchart TD
  IN["InlineText.swift"] --> MP["MarkupParser.swift"]
  ST["StructuredText"] --> MP
  MD["Parseur Markdown"] --> MP
  ST --> BL["BlockContent.swift"]
  BL --> TF["TextFragment.swift"]
  IN --> TF
  ST --> AT["Résolution des pièces jointes"]
```

## Essayer
Dans `Package.swift`, aucune commande à lancer :
```bash
.package(url: "https://github.com/gonzalezreal/textual", from: "0.1.0")
```

## Coût et pièges
Gratuit, écosystème Apple uniquement. La version de départ est 0.1.0 : l'API peut encore bouger.

## Ce que ce n'est pas
Pas un éditeur de texte ni une bibliothèque multiplateforme. Le parseur Markdown par défaut est celui de Foundation.

## Alternatives
MarkdownUI, prédécesseur cité, plus centré sur le seul rendu Markdown.

## Pour toi
À surveiller si vous construisez une interface de chat LLM sur iOS ou macOS, car le rendu des réponses y est central.

