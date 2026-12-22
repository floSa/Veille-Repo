---
schema: 1
depot: sipwise/rtpengine
source_readme_sha: 01f9230f9ad88be0
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# sipwise/rtpengine

> **Proxy** de flux RTP et UDP média, pour opérateurs de téléphonie SIP avec Kamailio.

## Le problème
Faire traverser NAT, chiffrement et réseaux différents à des flux voix et vidéo exige un relais média dédié.

## Ce que ça fait vraiment
Relaie et réécrit le SDP, gère ICE, SRTP/DTLS, multiplexage RTCP et transcodage.
Peut déléguer le transfert au noyau, avec repli en espace utilisateur.
Un démon séparé enregistre et mixe les flux.

## Comment c'est branché
```mermaid
flowchart TD
  CTRL["control_ng.c"] --> CALL["call.c"]
  CALL --> SDP["sdp.c"]
  CALL --> MS["media_socket.c"]
  MS --> CODEC["codec.c"]
  MS --> KRN["daemon/kernel.c"]
  KRN --> KMOD["nft_rtpengine.c"]
  CALL --> REC["recording-daemon/main.c"]
```

## Essayer
Aucune commande dans le README : voir la documentation de compilation et d'installation sur Read-the-Docs.

## Coût et pièges
Gratuit, mais Linux uniquement et pensé pour s'insérer derrière un proxy SIP ; le module noyau est à compiler.

## Ce que ce n'est pas
Pas un serveur SIP ni un PBX.
ZRTP n'est pas géré, il ne fait que traverser.

## Alternatives
Non nommées comme dépôts dans le README.

## Pour toi
À ignorer sauf si tu branches de l'IA vocale sur une infrastructure SIP ; dans ce cas, il mérite d'être réexaminé.

