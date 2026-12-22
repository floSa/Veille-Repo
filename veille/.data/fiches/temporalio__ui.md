---
schema: 1
depot: temporalio/ui
source_readme_sha: 1fed962f728d6a78
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [service tiers, Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# temporalio/ui

> **Interface web** pour inspecter et piloter les workflows d'un serveur Temporal.

## Le problème
Sans interface, suivre l'état et l'historique de workflows longs passe par la ligne de commande. Le débogage d'une exécution bloquée est pénible.

## Ce que ça fait vraiment
Une application Svelte, construite avec Vite et Tailwind, parle à un serveur Go qui relaie les appels gRPC de Temporal en HTTP. Elle gère l'authentification OAuth2 et OIDC avec renouvellement de jeton. Elle exige Temporal 1.16.0 ou plus récent.

## Comment c'est branché
```mermaid
flowchart TD
  ui["src : UI Svelte"] --> api["server : API Go"]
  api --> temporal["Serveur Temporal"]
  plugins["plugins Vite"] --> ui
  tests["tests Playwright"] --> ui
  ci[".github : releases"] --> api
```

## Essayer
```bash
brew install temporal
temporal server start-dev
pnpm install
pnpm dev
```

## Coût et pièges
Licence MIT, mais un serveur Temporal doit tourner à côté. Sous Windows, le démarrage automatique n'est pas assez testé selon le README.

## Ce que ce n'est pas
Ce n'est pas l'orchestrateur : sans serveur Temporal, l'interface n'affiche rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu orchestres des pipelines durables avec Temporal ; seule, cette interface n'apporte rien à un projet MLOps.

