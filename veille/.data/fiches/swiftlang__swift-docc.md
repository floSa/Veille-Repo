---
schema: 1
depot: swiftlang/swift-docc
source_readme_sha: e2320df0a950f1f4
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# swiftlang/swift-docc

> **Compilateur de documentation** pour frameworks et paquets Swift, à l'usage des développeurs.

## Le problème
Produire une documentation d'API et des tutoriels à partir de code Swift demande sinon un outillage maison.

## Ce que ça fait vraiment
La commande `docc` génère et prévisualise la documentation à partir des sources et d'articles.
Intégré à la chaîne d'outils Swift sur macOS et Linux, et à Xcode.
Un plugin SwiftPM séparé sert à publier pour un paquet.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["Sources/docc/"] --> CMD["DocCCommandLine"]
  CMD --> CORE["SwiftDocC"]
  CORE --> HTML["DocCHTML"]
  CORE --> COM["DocCCommon"]
  HTML --> COM
```

## Essayer
```bash
docc --help
xcrun docc
```

## Coût et pièges
Gratuit. Il faut la chaîne d'outils Swift ou Xcode.
La bibliothèque `SwiftDocC` ne garantit pas la stabilité de son API.

## Ce que ce n'est pas
Ce n'est pas un générateur de documentation pour d'autres langages.

## Alternatives
Aucune citée comme remplaçante dans le README.

## Pour toi
À ignorer, car il ne documente que du Swift, langage absent d'un travail data ou MLOps.

