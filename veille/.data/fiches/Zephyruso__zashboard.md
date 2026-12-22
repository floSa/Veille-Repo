---
schema: 1
depot: Zephyruso/zashboard
source_readme_sha: 42f39c4dcf40702e
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Zephyruso/zashboard

> **Tableau de bord web pour piloter un proxy Clash ou mihomo**, destiné à leurs utilisateurs.

## Le problème
Un cœur proxy se gère par API et fichiers de configuration, sans vue des connexions ni des nœuds.

## Ce que ça fait vraiment
Interface Vue 3 : proxies, tests de vitesse, connexions, règles, journaux, graphiques.
Se connecte à l'API Clash, installable en PWA.
Distribuée en fichiers statiques, en ligne ou en image Docker ; la prise en charge de sing-box a été retirée.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.ts"] --> R["src/router/index.ts"]
  R --> P["ProxiesPage.vue"]
  P --> ST["src/store/proxies.ts"]
  ST --> AS["assembly/backend.ts"]
  AS --> API["src/api/clash.ts"]
  API --> BK["Clash ou mihomo"]
```

## Essayer
```bash
docker run -d -p 80:80 ghcr.io/zephyruso/zashboard:latest
```

## Coût et pièges
Gratuit ; un backend mihomo ou Clash est indispensable. Le secret peut passer dans l'URL, donc dans l'historique du navigateur.

## Ce que ce n'est pas
Pas un proxy : il ne route aucun trafic. L'API du backend exposée sans secret reste un risque.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu exploites déjà mihomo : interface réseau personnelle, hors data et MLOps.

