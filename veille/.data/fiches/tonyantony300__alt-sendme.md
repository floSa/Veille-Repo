---
schema: 1
depot: tonyantony300/alt-sendme
source_readme_sha: 95635d9946e98f58
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# tonyantony300/alt-sendme

> **Transfert de fichiers pair à pair chiffré** (DashBeam), sans dépôt sur un serveur cloud.

## Le problème
Envoyer des gros fichiers via WeTransfer ou Drive impose quotas, comptes et copie chez un tiers.

## Ce que ça fait vraiment
Repose sur Iroh : QUIC, TLS 1.3 et blobs vérifiés par BLAKE3, avec reprise après coupure.
Tickets, liens ou QR, découverte sur le réseau local, appareils appairés.
Application Tauri, CLI, Android et web ; relais auto-hébergeables.

## Comment c'est branché
```mermaid
flowchart TD
  UI["Sender.tsx et Receiver.tsx"] --> CMD["commands.rs"]
  CMD --> NODE["node.rs"]
  NODE --> SEND["send.rs"]
  NODE --> RECV["receive.rs"]
  SEND --> PROTO["pairing.rs"]
  WASM["wasm-bridge"] --> NODE
```

## Essayer
Aucune commande documentée dans le README : télécharger un installateur ou le CLI depuis les releases.

## Coût et pièges
Gratuit. Environ un transfert sur dix passe par un relais, faute de chemin direct.
mDNS est souvent bloqué sur les Wi-Fi invités et VPN.

## Ce que ce n'est pas
Ce n'est pas un stockage : les deux appareils doivent communiquer.
La version web a un débit limité ; les chiffres de vitesse sont ceux du projet.

## Alternatives
Le README compare à Blip, LocalSend, Magic Wormhole et PairDrop, sans lier leurs dépôts.

## Pour toi
À surveiller : pratique pour déplacer des poids de modèles ou des jeux de données entre machines sans passer par un cloud.

