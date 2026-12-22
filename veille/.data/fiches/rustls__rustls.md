---
schema: 1
depot: rustls/rustls
source_readme_sha: f06d8df12d480577
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# rustls/rustls

> **Bibliothèque TLS en Rust, client et serveur, avec fournisseur cryptographique interchangeable.**

## Le problème
Configurer TLS à la main expose à des options obsolètes ou non sûres.

## Ce que ça fait vraiment
Implémente TLS 1.2 et 1.3 côté client et serveur, sans option de cryptographie obsolète par défaut.
Délègue les primitives à un fournisseur : `rustls-aws-lc-rs` (recommandé, post-quantique) ou `rustls-ring`.
Est validée par tests, conformité bogo, fuzzing et bancs de mesure.

## Comment c'est branché
```mermaid
flowchart TD
  EX["examples/src"] --> UTIL["rustls-util"]
  UTIL --> LIB["rustls/src"]
  AWS["rustls-aws-lc-rs"] --> LIB
  TST["rustls-test/tests"] --> LIB
  BOGO["bogo/src"] --> LIB
  FUZZ["fuzz/fuzzers"] --> LIB
```

## Essayer
```bash
cargo run --bin tls-client-mio -- --http jbp.io
cargo run --bin tls-server-mio -- --certs test-ca/rsa-2048/end.fullchain --key test-ca/rsa-2048/end.key -p 8443 echo
```

## Coût et pièges
Gratuit ; licence non identifiée par GitHub, à lire dans le dépôt.
Depuis la version 0.24, il faut fournir explicitement le fournisseur cryptographique ; aws-lc-rs compile mal sur certaines plateformes.

## Ce que ce n'est pas
Pas un serveur ni un proxy TLS prêt à l'emploi.
L'API peut encore évoluer.

## Alternatives
tofay/rustls-openssl : fournisseur basé sur OpenSSL si c'est une contrainte.
microsoft/rustls-symcrypt : pour SymCrypt de Microsoft.

## Pour toi
À surveiller : tu l'utiliseras surtout indirectement, à travers des outils Rust, et rarement à la main en data.

