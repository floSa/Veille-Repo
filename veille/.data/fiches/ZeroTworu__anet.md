---
schema: 1
depot: ZeroTworu/anet
source_readme_sha: b3f5ef9b19cc3667
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# ZeroTworu/anet

> **VPN privé** en Rust avec protocole maison, pour relier un cercle de proches.

## Le problème
Les VPN courants sont repérables et bloqués sur certains réseaux, et se montrent fragiles avec de fortes pertes de paquets.

## Ce que ça fait vraiment
Protocole ASTP chiffré (ChaCha20Poly1305 et X25519) au trafic proche du bruit aléatoire. Clients Linux, Windows et Android sur un noyau commun, transports QUIC, WebSocket ou WebRTC, serveur, authentification et interface d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["anet-client-cli"] --> CORE["anet-client-core"]
  GUI["anet-client-gui"] --> CORE
  CORE --> QUIC["transport/quic.rs"]
  QUIC --> SERV["anet-server"]
  SERV --> AUTH["anet-auth"]
  WEB["anet-webui"] --> AUTH
  CORE --> PROTO["anet-common"]
```

## Essayer
```bash
make all
make cert
```

## Coût et pièges
Gratuit, mais il faut Rust et un serveur à vous. L'image Docker tierce citée n'a pas été vérifiée par l'auteur.

## Ce que ce n'est pas
Ce n'est pas un service VPN clé en main. Le protocole maison n'a pas d'audit documenté, et une partie de la doc est générée par IA.

## Alternatives
Aucune citée comme concurrente dans le README.

## Pour toi
À ignorer pour un usage professionnel : un protocole non audité ne doit pas protéger des données sensibles.

