---
schema: 1
depot: quinn-rs/quinn
source_readme_sha: fc2337396f04272b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# quinn-rs/quinn

> **Implémentation du protocole QUIC** en Rust asynchrone, pour développeurs réseau.

## Le problème
Écrire soi-même QUIC, avec flux multiplexés et chiffrement, est un travail lourd et risqué.

## Ce que ça fait vraiment
`quinn` offre l'API asynchrone sur tokio, `quinn-proto` la machine à états sans entrée-sortie, `quinn-udp` les sockets.
Client et serveur, datagrammes applicatifs, cryptographie interchangeable basée sur rustls.
Les clients valident les certificats par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  ep["quinn/src/endpoint.rs"] --> pe["quinn-proto endpoint.rs"]
  conn["quinn/src/connection.rs"] --> pc["connection/mod.rs"]
  ep --> rt["runtime/tokio.rs"]
  rt --> udp["quinn-udp"]
  pc --> crypto["crypto/rustls.rs"]
  pc --> frame["frame.rs"]
```

## Essayer
```bash
cargo run --example server ./
cargo run --example client https://localhost:4433/Cargo.toml
```

## Coût et pièges
Rust 1.80 minimum. Les hauts débits peuvent exiger d'agrandir les tampons UDP, avec des droits élevés sous Linux.

## Ce que ce n'est pas
Ce n'est pas un serveur HTTP/3 : c'est la couche de transport.
Pas d'interface C fournie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu écris un service Rust de transfert à faible latence ; en Python data, ce niveau réseau ne t'atteint pas.

