---
schema: 1
depot: cloudflare/quiche
source_readme_sha: b508071b040d926d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# cloudflare/quiche

> **Implémentation Rust** de QUIC et HTTP/3, à intégrer dans sa propre boucle d'événements.

## Le problème
Écrire soi-même QUIC et HTTP/3 implique TLS, contrôle de congestion et état de connexion.
C'est un travail long et source de failles d'interopérabilité.

## Ce que ça fait vraiment
L'application crée une `Config`, ouvre une connexion, puis passe les paquets à `recv` et `send`.
Les sockets, les temporisateurs et l'espacement des envois restent à sa charge.
Un module HTTP/3 offre une API de plus haut niveau ; une API C est activable avec la feature `ffi`.
Le dépôt contient aussi une couche Tokio, des clients en ligne de commande et des outils qlog.

## Comment c'est branché
```mermaid
flowchart TD
  APP["apps/client.rs"] --> CONN["quiche/lib.rs connexion"]
  CONN --> TLS["tls/mod.rs"]
  CONN --> PKT["packet.rs"]
  CONN --> REC["recovery/mod.rs"]
  H3["h3/mod.rs"] --> CONN
  WK["tokio-quiche worker.rs"] --> CONN
```

## Essayer
```bash
git clone https://github.com/cloudflare/quiche
cargo build --examples
cargo run --bin quiche-client -- https://cloudflare-quic.com/
```

## Coût et pièges
Gratuit. Il faut Rust 1.88+ et `cmake` pour BoringSSL, plus NASM sous Windows.
Plusieurs limites de flux et de données valent zéro par défaut : à régler sous peine de blocage.

## Ce que ce n'est pas
Pas un serveur web prêt à l'emploi : les applications fournies ne sont pas destinées à la production.
La bibliothèque ne gère ni les entrées-sorties ni la boucle d'événements.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est de la plomberie réseau de bas niveau qu'un projet data consomme via un proxy ou un serveur existant.

