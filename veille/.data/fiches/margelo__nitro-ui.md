---
schema: 1
depot: margelo/nitro-ui
source_readme_sha: cddd94e70a423b98
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# margelo/nitro-ui

> **Framework** pour construire des applications iOS et Android natives en React et TypeScript.

## Le problème
Les couches entre JavaScript et vues natives coûtent en latence et en code de liaison.

## Ce que ça fait vraiment
Rend de vraies vues UIKit et Android sur le fil principal, appelle Swift et Kotlin par des liaisons typées générées par Nitro. Mise en page par Lynx Starlight ou Yoga, paquets cœur précompilés avec Static Hermes.

## Comment c'est branché
```mermaid
flowchart TD
  EX["apps/example"] --> REN["nitro-ui-renderer"]
  EX --> NAV["nitro-ui-navigation"]
  EX --> NET["nitro-networking"]
  NAV --> REN
  REN --> CORE["nitro-ui-core"]
  NET --> CORE
```

## Essayer
```bash
bunx create-nitro-ui@latest MyApp
cd MyApp
bun run start
```

## Coût et pièges
iOS exige un Mac Apple Silicon avec Xcode 27. Projet de septembre 2026 avec 578 issues ouvertes.

## Ce que ce n'est pas
Pas React Native ni Expo, même si l'écriture ressemble : une migration est nécessaire.

## Alternatives
non documenté

## Pour toi
À surveiller seulement si tu dois livrer une application mobile autour d'un modèle : le projet est trop jeune pour s'y engager.

