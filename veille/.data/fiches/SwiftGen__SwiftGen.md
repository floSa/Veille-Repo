---
schema: 1
depot: SwiftGen/SwiftGen
source_readme_sha: babcd8ff91324d74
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

# SwiftGen/SwiftGen

> **Générateur de code Swift** typé à partir des ressources d'un projet Apple.

## Le problème
Désigner images, polices ou traductions par des chaînes provoque des plantages à l'exécution.

## Ce que ça fait vraiment
Lit catalogues d'assets, couleurs, Core Data, polices, JSON, YAML, plists et chaînes localisées.
Produit des constantes via des gabarits Stencil, personnalisables.
Se pilote par un fichier swiftgen.yml, lancé à chaque build.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.swift"] --> CFG["SwiftGenCLI/Config"]
  CFG --> PRS["SwiftGenKit/Parsers"]
  PRS --> CTX["SwiftGenKit/Stencil"]
  CTX --> TPL["templates"]
  TPL --> OUT["Code Swift généré"]
```

## Essayer
```bash
brew install swiftgen
swiftgen config init
swiftgen config run
```

## Coût et pièges
Gratuit. Tous les collègues doivent utiliser la même version ; les gabarits cités vont jusqu'à Swift 5.

## Ce que ce n'est pas
Pas une bibliothèque embarquée à l'exécution. Rien hors de l'écosystème Apple.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
Ignorer : outil iOS, sans application à un travail data ou IA.

