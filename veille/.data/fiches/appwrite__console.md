---
schema: 1
depot: appwrite/console
source_readme_sha: 375148cd29a89bfb
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé]
verdict: ignorer
---

# appwrite/console

> **Interface web d'administration d'une instance Appwrite, écrite en SvelteKit.**

## Le problème
Configurer un backend Appwrite uniquement par API est peu pratique.

## Ce que ça fait vraiment
Fournit l'interface graphique d'Appwrite, construite avec Svelte et SvelteKit, servie par nginx en Docker. Des parcours Playwright la testent. Le dépôt est archivé.

## Comment c'est branché
```mermaid
flowchart TD
  HK["src/hooks.server.ts"] --> RT["src/routes"]
  RT --> LB["src/lib"]
  LB --> TH["src/themes"]
  VC["vite.config.ts"] --> BJ["build.js"]
  BJ --> DK["Dockerfile"]
  E2["e2e/journeys"] --> RT
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Nécessite une instance Appwrite. Le code n'est plus mis à jour dans ce dépôt.

## Ce que ce n'est pas
Ce n'est pas Appwrite lui-même, seulement son interface. Le README ne dit pas où le développement continue.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : dépôt archivé et interface liée à un seul produit.

