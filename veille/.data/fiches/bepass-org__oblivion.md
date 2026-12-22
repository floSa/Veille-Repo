---
schema: 1
depot: bepass-org/oblivion
source_readme_sha: 1f1869e7b700fb56
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# bepass-org/oblivion

> **Client Warp non officiel** pour Android, Windows et Linux, pour contourner des réseaux filtrés.

## Le problème
Sur des réseaux censurés ou instables, les clients VPN classiques sont bloqués.

## Ce que ça fait vraiment
Tunnel MASQUE ou WireGuard via Cloudflare Warp, camouflage TLS, options Psiphon et Tor, règles de trafic et exclusion d'applications. Interface Flutter sur noyau Rust.

## Comment c'est branché
```mermaid
flowchart TD
  UI["home_screen.dart"] --> PR["tunnel_providers.dart"]
  PR --> CH["tunnel_channel.dart"]
  CH --> KT["OblivionPlugin.kt"]
  KT --> V["AetherVpnService.kt"]
  CH --> R["lib.rs"]
  R --> SU["supervisor.rs"]
  SU --> T["tunnel.rs"]
```

## Essayer
```bash
git clone --recursive https://github.com/bepass-org/oblivion.git
tools/fetch-psiphon-servers.sh
flutter pub get
flutter build linux --release
```

## Coût et pièges
Sur ordinateur, proxy SOCKS5 local ; le routage complet exige les droits administrateur. Compiler demande Flutter, Rust et Go. Le noyau Aether est sous AGPL-3.0.

## Ce que ce n'est pas
Pas un produit Cloudflare. Il ne garantit pas l'anonymat, et son usage peut être réglementé selon le pays.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outil réseau personnel, sans rapport avec le travail data.

