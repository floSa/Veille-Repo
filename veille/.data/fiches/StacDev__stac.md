---
schema: 1
depot: StacDev/stac
source_readme_sha: 1a60a6241c787af0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# StacDev/stac

> **Cadre Flutter** qui décrit des interfaces en Dart puis les rend dynamiquement.

## Le problème
Modifier l'interface d'une application publiée exige normalement une nouvelle version.

## Ce que ça fait vraiment
D'après le code : un paquet de modèles (`stac_core`), un moteur de rendu (`stac`), une ligne de commande, une extension VS Code et un bac à sable. Le README fourni se réduit à un renvoi vers `packages/stac/README.md`.

## Comment c'est branché
```mermaid
flowchart TD
  BR["bricks/stac_parser/"] --> CLI["stac_cli/"]
  CLI --> CORE["stac_core/"]
  CORE --> STAC["stac/"]
  STAC --> WV["stac_webview/"]
  PLAY["stac_playground/"] --> STAC
  VS["tools/stac-vscode/"] --> CLI
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Demande Flutter et Dart. Un service en ligne ou un coût éventuel ne sont pas documentés ici.

## Ce que ce n'est pas
Pas un générateur d'interfaces par IA. Les capacités exactes restent à vérifier dans le README du paquet.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car le développement d'interfaces mobiles sort du périmètre data et MLOps.

