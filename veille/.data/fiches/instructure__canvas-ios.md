---
schema: 1
depot: instructure/canvas-ios
source_readme_sha: e1e73ed5c316e4cf
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# instructure/canvas-ios

> **Applications iOS** de la plateforme pédagogique Canvas pour élèves, enseignants et parents.

## Le problème
Les établissements sous Canvas ont besoin d'accéder aux cours depuis un iPhone ou un iPad.

## Ce que ça fait vraiment
Plusieurs applications Swift partagent un socle `Core` pour le réseau et les modèles, avec des bibliothèques d'interface. Des configurations MDM sont prises en charge. Les scripts génèrent icônes et secrets.

## Comment c'est branché
```mermaid
flowchart TD
  STU["Student/"] --> CORE["Core/Core/"]
  TEA["Teacher/"] --> CORE
  PAR["Parent/"] --> CORE
  CORE --> BL["packages/BusinessLogic/"]
  STU --> INST["packages/InstUI/"]
  BIT[".bitrise/"] --> TP["TestPlans/"]
```

## Essayer
```bash
git clone git@github.com:instructure/canvas-ios.git
make provision
make sync
yarn test --scheme Core
```

## Coût et pièges
macOS avec Xcode et Homebrew. Il faut une instance Canvas. Distribuer votre propre version exige des licences PSPDFKit payantes.

## Ce que ce n'est pas
Pas la plateforme Canvas elle-même. Aucune licence déclarée, donc pas de réutilisation libre.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : application iOS propre à un produit, sans lien avec la data et sans licence.

