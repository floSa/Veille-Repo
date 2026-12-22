---
schema: 1
depot: luckjiawei/frpc-desktop
source_readme_sha: 00c94a902a443e02
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# luckjiawei/frpc-desktop

> **Client graphique multiplateforme pour frp**, qui configure des tunnels sans éditer de fichiers.

## Le problème
Exposer un service derrière un NAT avec frp impose d'écrire et maintenir des fichiers de configuration à la main.

## Ce que ça fait vraiment
Interface Vue sur un backend Rust (Tauri) qui lance les processus frpc et cloudflared.
Télécharge la version de frpc voulue, avec miroirs possibles.
Tunnels et réglages stockés en SQLite ; import de `frpc.toml`, démarrage automatique.
Proxys TCP, UDP, STCP et XTCP.

## Comment c'est branché
```mermaid
flowchart TD
  VIEW["src/views/tunnel/index.vue"] --> STORE["src/store/tunnel.ts"]
  STORE --> IPC["src/core/IpcRouter.ts"]
  IPC --> CMD["commands/mod.rs"]
  CMD --> PROC["process/mod.rs"]
  PROC --> FRPC["providers/frpc.rs"]
  PROC --> CF["providers/cloudflared.rs"]
  CMD --> DB["db/tunnel_repo.rs"]
```

## Essayer
```bash
npm ci
npm run tauri:dev
npm run tauri:build
```
Commandes de développement ; il faut Node.js 22.12+ et Rust stable.

## Coût et pièges
Gratuit (MIT), mais il faut un serveur frps accessible. Sur macOS, l'application peut être signalée endommagée (`sudo xattr -cr Frpc-Desktop.app`).

## Ce que ce n'est pas
Ce n'est pas le serveur de tunnel : seul le côté client est géré.
Ouvrir un service sur Internet reste un risque à évaluer soi-même.

## Alternatives
- Podux : interface web du même auteur, pour gérer frpc depuis un navigateur.

## Pour toi
Ignorer : outil réseau de confort, sans apport propre pour un travail data ou MLOps.

