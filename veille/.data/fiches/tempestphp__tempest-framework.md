---
schema: 1
depot: tempestphp/tempest-framework
source_readme_sha: 5d45e59890ea7730
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# tempestphp/tempest-framework

> **Framework PHP** qui vise peu de configuration, pour les développeurs d'applications web et console.

## Le problème
Les frameworks PHP imposent beaucoup de code et de configuration propres à eux-mêmes.

## Ce que ça fait vraiment
Routes et commandes console déclarées par attributs PHP sur des méthodes.
Mappe les requêtes vers des objets et gère migrations et événements.
Monorepo où routeur, base de données, console, validation et génération sont des paquets séparés.

## Comment c'est branché
```mermaid
flowchart TD
  PUB["public/index.php"] --> SRC["src/Tempest"]
  BIN["tempest"] --> CON["packages/console"]
  SRC --> ROUTER["packages/router"]
  SRC --> DB["packages/database"]
  ROUTER --> VAL["packages/validation"]
  DB --> VAL
  CON --> GEN["packages/generation"]
```

## Essayer
```bash
composer create-project tempest/app <name>
composer require tempest/framework
```

## Coût et pièges
Gratuit, licence MIT. Nécessite PHP et Composer ; la version PHP requise n'est pas précisée dans le README.

## Ce que ce n'est pas
Pas un CMS ni une application prête à l'emploi.
Le README ne publie ni mesures de performance ni garanties de compatibilité.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : framework web PHP, loin d'une pile data ou IA généralement en Python.

