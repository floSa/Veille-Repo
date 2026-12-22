---
schema: 1
depot: geode-sdk/website
source_readme_sha: 4bed6aca05516e96
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# geode-sdk/website

> **Site SvelteKit de Geode**, plateforme de mods pour Geometry Dash, pour joueurs et développeurs.

## Le problème
Les joueurs doivent trouver les mods et leurs auteurs, et les développeurs se connecter.
Une API seule ne suffit pas à cet usage.

## Ce que ça fait vraiment
Liste mods et développeurs en interrogeant l'API Geode, avec pages de détail.
Gère une connexion GitHub.
Peut mettre en cache certaines données dans Redis côté serveur, désactivé par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  LAY["+layout.svelte"] --> MODS["routes mods"]
  LAY --> DEVS["routes developers"]
  LAY --> LOG["login/github"]
  MODS --> API["lib api/models"]
  DEVS --> API
  API --> SRV["server/redis.ts et cache.ts"]
```

## Essayer
```bash
npm install
npm run dev
npm run build
npm run preview
```

## Coût et pièges
Node requis. Par défaut le site interroge api.geode-sdk.org ; Redis est optionnel. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas le chargeur de mods ni l'API elle-même.
Ce n'est pas un gabarit libre de droits.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : site d'une communauté de modding, sans apport pour un travail data ou IA.

