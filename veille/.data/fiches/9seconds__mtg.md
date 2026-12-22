---
schema: 1
depot: 9seconds/mtg
source_readme_sha: 60722cf3979314f0
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# 9seconds/mtg

> **Proxy MTProto pour Telegram**, destiné aux utilisateurs de réseaux censurés.

## Le problème
Dans certains pays, l'accès à Telegram est bloqué ou détecté.

## Ce que ça fait vraiment
Proxy en Go qui imite le trafic TLS d'un site réel, renvoie les intrus vers ce site et rejette les rejeux.
Listes de blocage, chaînage SOCKS5, métriques Prometheus et statsd ; pas de gestion d'utilisateurs.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> P["mtglib/proxy.go"]
  P --> A["accept.go"]
  A --> TLS["internal/tls/fake"]
  TLS --> O["obfuscator.go"]
  O --> R["relay.go"]
  R --> DC["dc/telegram.go"]
```

## Essayer
```bash
docker pull nineseconds/mtg:2
docker run --rm nineseconds/mtg:2 generate-secret --hex google.com
mtg simple-run -n 1.1.1.1 -t 30s -a 512kib 127.0.0.1:3128 7hBO-dCS4EBzenlKbdLFxyNnb29nbGUuY29t
```

## Coût et pièges
Serveur public à louer. La liste de blocage par défaut rejette les clients du réseau local. Le secret doit rester privé.

## Ce que ce n'est pas
Pas un VPN : seul Telegram passe. Pas d'adtag en version 2.

## Alternatives
- telemt : si tu veux l'adtag.
- mtg-multi : si tu veux plusieurs secrets.

## Pour toi
À ignorer hors besoin d'accès à Telegram en zone censurée ; ses métriques Prometheus n'en font pas un outil de métier.

