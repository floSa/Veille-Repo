---
schema: 1
depot: scinfu/SwiftSoup
source_readme_sha: 2a4f92f1223818cc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# scinfu/SwiftSoup

> **Bibliothèque Swift** d'analyse et de manipulation HTML et XML, portage de jsoup.

## Le problème
Extraire des données d'un HTML mal formé avec des expressions régulières est fragile. Swift n'a pas cet outil en standard.

## Ce que ça fait vraiment
Analyse du HTML ou du XML depuis une chaîne, un fichier ou une URL, selon les règles HTML5.
Cherche avec des sélecteurs CSS et parcourt le DOM.
Modifie éléments, attributs et texte.
Nettoie du contenu utilisateur avec une liste blanche contre les injections XSS.

## Comment c'est branché
```mermaid
flowchart TD
  PRS["Parser.swift"] --> TOK["Tokeniser.swift"]
  TOK --> TB["HtmlTreeBuilder.swift"]
  TB --> DOC["Document.swift"]
  DOC --> QP["QueryParser.swift"]
  QP --> COL["Collector.swift"]
  CLN["Cleaner.swift"] --> WL["Whitelist.swift"]
  CLN --> DOC
```

## Essayer
```bash
swift run -c release SwiftSoupProfile --fixtures /path/to/fixtures
```
Pour l'intégrer, ajouter `.package(url: "https://github.com/scinfu/SwiftSoup.git", from: "2.6.0")` à `Package.swift`.

## Coût et pièges
Gratuit, Swift 5 pour les versions 2.x. Si l'encodage d'une page est indéterminé, le README conseille d'analyser les octets bruts plutôt que `String(contentsOf:)`.

## Ce que ce n'est pas
Ce n'est pas un navigateur : aucun JavaScript n'est exécuté. Ce n'est pas un robot d'exploration.

## Alternatives
Aucune alternative en Swift nommée dans le README, qui cite seulement jsoup comme origine Java.

## Pour toi
À ignorer en data ou IA, où l'extraction HTML se fait surtout en Python ; utile uniquement si tu écris une application Apple.

