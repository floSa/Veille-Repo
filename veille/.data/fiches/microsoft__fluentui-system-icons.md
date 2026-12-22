---
schema: 1
depot: microsoft/fluentui-system-icons
source_readme_sha: be812b6052f76d13
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/fluentui-system-icons

> **Collection d'icônes Microsoft** pour Android, iOS, macOS, Flutter et le web.

## Le problème
Réunir des icônes cohérentes, en plusieurs tailles et sens de lecture, sur chaque plateforme.

## Ce que ça fait vraiment
Fournit des icônes en versions normale et pleine, en SVG et en bibliothèques natives.
Des métadonnées indiquent le comportement de droite à gauche.
Les scripts de `importer/` génèrent bibliothèques et polices.

## Comment c'est branché
```mermaid
flowchart TD
  gen["importer/generate.js"] --> and["android/library"]
  gen --> ios["ios/"]
  font["importer/generateFont.js"] --> fonts["fonts/"]
  font --> flu["flutter/lib"]
  gen --> react["packages/react-icons"]
  and --> demo["android/sample-showcase"]
```

## Essayer
```bash
corepack enable
yarn install
yarn nx run system-icons-processing:check:assets-metadata
```

## Coût et pièges
Gratuit, MIT. Pour un usage simple, les SVG se copient directement ; l'installation passe par Maven, CocoaPods ou pub.

## Ce que ce n'est pas
Pas une bibliothèque de composants d'interface.
Les commandes ci-dessus servent aux contributeurs, pas aux utilisateurs.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : ressource de design, au mieux quelques SVG pour un schéma ou une application.

