---
schema: 1
depot: clash-verge-rev/clash-verge-rev
source_readme_sha: d2a8171e5c7f7c62
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# clash-verge-rev/clash-verge-rev

> **Interface de bureau** pour le cœur proxy Clash Meta (mihomo), sur Windows, Linux et macOS.

## Le problème
Configurer un cœur proxy à coups de fichiers et de ligne de commande est fastidieux et source d'erreurs.

## Ce que ça fait vraiment
Application Tauri qui embarque mihomo, gère profils et règles, propose le proxy système et le mode TUN.
Elle permet d'éditer nœuds et règles, d'enrichir la configuration par fusion ou script, et de sauvegarder via WebDAV.
Le front appelle des commandes natives Rust qui pilotent le cycle de vie du cœur.

## Comment c'est branché
```mermaid
flowchart TD
  user(("Desktop user")) --> main["main.tsx"]
  main --> cmds["cmds.ts"]
  cmds --> native["Native commands"]
  native --> manager["core/manager/mod.rs"]
  manager --> config["config.rs"]
  config --> profiles[("profiles.rs")]
```

## Essayer
```bash
pnpm i
pnpm run prebuild
pnpm dev
```
Pour l'usage courant, télécharger le paquet depuis la page Release.

## Coût et pièges
L'application est gratuite mais il faut ses propres serveurs ou abonnement proxy. Le README porte des publicités pour des fournisseurs payants, à ne pas prendre pour une recommandation technique.

## Ce que ce n'est pas
Ce n'est pas un service VPN : aucun serveur n'est fourni. Le code est sous GPL-3.0, et le développement exige les prérequis de Tauri.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Sans rapport avec la data ou le MLOps : c'est un client réseau personnel, à considérer seulement si tu as déjà un besoin de proxy.

