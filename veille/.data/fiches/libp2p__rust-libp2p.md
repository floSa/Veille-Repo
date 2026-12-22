---
schema: 1
depot: libp2p/rust-libp2p
source_readme_sha: 61d127bb3dd03c20
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# libp2p/rust-libp2p

> **Pile réseau pair-à-pair modulaire** en Rust, implémentant la spécification libp2p.

## Le problème
Bâtir un réseau pair-à-pair impose de gérer transports, chiffrement, multiplexage, découverte et diffusion.

## Ce que ça fait vraiment
`core` définit les interfaces de transport et de multiplexage, des crates les implémentent, `swarm` orchestre les connexions et des protocoles comme gossipsub, kad ou relay s'y branchent. Utilisée par Substrate et Lighthouse, entre autres.

## Comment c'est branché
```mermaid
flowchart TD
  id["identity/"] --> core["core/"]
  trans["transports/"] --> core
  mux["muxers/yamux"] --> core
  core --> swarm["swarm/"]
  swarm --> gos["protocols/gossipsub"]
  swarm --> kad["protocols/kad"]
  gos --> facade["libp2p/"]
```

## Essayer
Aucune commande documentée ; des exemples sont dans le dossier des examples, documentation sur docs.rs.

## Coût et pièges
Gratuit. Rust requis ; l'assemblage des briques demande de comprendre le modèle `NetworkBehaviour`.

## Ce que ce n'est pas
Pas un réseau prêt à l'emploi ni un service : une bibliothèque. Les failles se signalent en privé.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À ignorer sauf si tu construis un système distribué sans serveur central ; rare en data et MLOps classiques.

