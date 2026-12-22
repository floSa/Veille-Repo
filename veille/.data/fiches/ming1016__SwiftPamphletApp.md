---
schema: 1
depot: ming1016/SwiftPamphletApp
source_readme_sha: c58e34e0ea80cf76
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# ming1016/SwiftPamphletApp

> **Manuel Swift en application macOS**, en chinois, avec gestion personnelle de ressources.

## Le problème
Les notes, liens et exemples d'apprentissage Apple se dispersent et les pages disparaissent.

## Ce que ça fait vraiment
Contenus sur Swift, SwiftUI, SwiftData et informatique.
Favoris, sauvegarde hors ligne de pages, liens entre notions et ressources, suivi de dépôts GitHub.
Construite avec SwiftData.

## Comment c'est branché
```mermaid
flowchart TD
  X["project.pbxproj"] --> G["Guide"]
  G --> I["InfoOrganizer"]
  I --> S["SharePackage"]
  G --> R["Resource"]
  I --> R
```

## Essayer
Aucune commande documentée : installer depuis le Mac App Store.

## Coût et pièges
macOS uniquement ; le suivi GitHub demande un token à saisir dans les réglages.

## Ce que ce n'est pas
Ce n'est pas une documentation officielle Apple ni un outil multiplateforme.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf apprentissage de Swift en chinois : aucun apport côté data.

