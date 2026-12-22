---
schema: 1
depot: goravel/goravel
source_readme_sha: dd1ea39e6037d68a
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

# goravel/goravel

> **Squelette web en Go** inspiré de Laravel, pour développeurs venant de PHP.

## Le problème
En Go, assembler routage, ORM, files, cache et authentification reste à la charge de chacun.

## Ce que ça fait vraiment
Fournit console, authentification, ORM, migrations, files d'attente, planification, gRPC, mail, stockage et tests, avec la même organisation que Laravel.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> B["bootstrap/app.go"]
  B --> P["bootstrap/providers.go"]
  B --> R["routes/web.go"]
  R --> C["user_controller.go"]
  C --> O["app/facades/orm.go"]
  O --> D["config/database.go"]
  O --> MG["database/migrations"]
```

## Essayer
Aucune commande documentée dans le README : voir la documentation en ligne.

## Coût et pièges
Go requis, plus une base de données et Redis selon les modules utilisés.

## Ce que ce n'est pas
Pas une bibliothèque minimale : on adopte sa structure et ses façades.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : en data et IA ton écosystème est Python ; utile seulement pour un back-end Go de style Laravel.

