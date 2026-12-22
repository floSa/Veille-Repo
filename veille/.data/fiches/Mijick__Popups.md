---
schema: 1
depot: Mijick/Popups
source_readme_sha: ba10404b058e9ded
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# Mijick/Popups

> **Bibliothèque** SwiftUI pour popups, alertes, feuilles redimensionnables et bannières sur plateformes Apple.

## Le problème
Créer des popups personnalisés et empilables en SwiftUI demande beaucoup de code.

## Ce que ça fait vraiment
Positions haut, centre ou bas, empilement, hauteur automatique, fermeture programmée et gestes, sur iOS, macOS, tvOS, watchOS et visionOS.

## Comment c'est branché
```mermaid
flowchart TD
  PS["Package.swift"] --> PU["Sources/Public"]
  PD["MijickPopups.podspec"] --> PU
  PU --> IN["Sources/Internal"]
  T1["Tests PopupID"] --> IN
  T2["Tests PopupStack"] --> IN
```

## Essayer
Aucune commande documentée : voir le site de documentation de la bibliothèque.

## Coût et pièges
Gratuit. Aucun push depuis plus d'un an, 32 issues ouvertes.

## Ce que ce n'est pas
Pas un kit d'interface complet et inutile hors écosystème Apple.

## Alternatives
non documenté

## Pour toi
À ignorer : composant d'interface Apple, sans lien avec la data ou l'IA.

