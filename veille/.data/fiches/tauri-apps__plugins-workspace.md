---
schema: 1
depot: tauri-apps/plugins-workspace
source_readme_sha: 1c78262bf6b0dcb0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# tauri-apps/plugins-workspace

> **Plugins** officiels de Tauri, pour les développeurs d'applications de bureau et mobiles.

## Le problème
Accéder aux fichiers, notifications, SQL ou mises à jour depuis Tauri demanderait d'écrire du code natif.

## Ce que ça fait vraiment
Monorepo de plugins, chacun avec une partie Rust et une API JavaScript : fs, sql, http, updater, notification, store, shell, etc. Un tableau précise le support par plateforme.

## Comment c'est branché
```mermaid
flowchart TD
  C["Cargo.toml"] --> P["plugins/"]
  W["pnpm-workspace.yaml"] --> P
  T["shared/template"] --> P
  P --> E["examples/api"]
  E --> E2E["packages/api-e2e"]
  CI[".scripts/ci"] --> C
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Rust 1.90 minimum. Le support varie selon la plateforme, avec des cases non testées ; 490 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas Tauri lui-même, et tous les plugins ne fonctionnent pas sur mobile.

## Alternatives
non documenté

## Pour toi
À surveiller si tu veux emballer un outil IA local en application de bureau : les plugins sql, fs et updater évitent du code natif.

