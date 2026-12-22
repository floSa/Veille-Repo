---
schema: 1
depot: coturn/coturn
source_readme_sha: 376359ad49b419f9
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# coturn/coturn

> **Serveur TURN et STUN** libre pour relayer les flux VoIP et WebRTC à travers les NAT.

## Le problème
Deux clients derrière des NAT ne peuvent souvent pas se joindre directement.

## Ce que ça fait vraiment
Relaie en UDP, TCP, TLS et DTLS, avec authentification longue durée ou par secret temporaire.
Bases d'utilisateurs SQLite, PostgreSQL, MySQL, Redis ou MongoDB.
Métriques Prometheus et interface d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  MR["mainrelay.c"] --> NE["netengine.c"]
  NE --> TS["ns_turn_server.c"]
  TS --> AL["ns_turn_allocation.c"]
  TS --> DB["dbdrivers"]
  MR --> PR["prom.c"]
  MR --> AD["turn_admin_server.c"]
```

## Essayer
```bash
apt install coturn
turnserver --log-file stdout
```

## Coût et pièges
Gratuit ; la bande passante relayée est à ta charge. Docker expose une large plage de ports UDP. Prometheus absent du paquet apt. Configurer l'authentification avant exposition.

## Ce que ce n'est pas
Pas un serveur de signalisation ni de conférence.
Une partie des ajouts d'authentification du RFC 8489 n'est pas implémentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : brique nécessaire seulement si tu déploies une application audio ou vidéo temps réel.

