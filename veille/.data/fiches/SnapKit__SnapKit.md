---
schema: 1
depot: SnapKit/SnapKit
source_readme_sha: 353e65073603b4e1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# SnapKit/SnapKit

> **DSL Swift** simplifiant les contraintes Auto Layout, pour développeurs iOS et macOS.

## Le problème
Écrire les contraintes Auto Layout en code natif est verbeux et propice aux erreurs.

## Ce que ça fait vraiment
On appelle `snp.makeConstraints` sur une vue ; un constructeur chaîné produit des contraintes activées en `LayoutConstraint` natifs. Cible iOS 14+, macOS 12+ et tvOS 14+.

## Comment c'est branché
```mermaid
flowchart TD
  VD["ConstraintViewDSL.swift"] --> MK["ConstraintMaker.swift"]
  MK --> EX["MakerExtendable"]
  EX --> RL["MakerRelatable"]
  RL --> FN["MakerFinalizable"]
  FN --> C["Constraint.swift"]
  C --> LC["LayoutConstraint.swift"]
```

## Essayer
Aucune commande documentée. L'intégration passe par Swift Package Manager, version 6.0.0, dans `Package.swift`.

## Coût et pièges
Gratuit sous MIT. Demande Xcode 26+ et la chaîne Swift 6.0+.

## Ce que ce n'est pas
Pas un framework d'interface : il ne gère que les contraintes Auto Layout. Il ne concerne pas les interfaces déclaratives non fondées sur Auto Layout.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car c'est une brique d'interface Apple sans lien avec la data, l'IA ou le MLOps.

