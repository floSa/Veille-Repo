---
schema: 1
depot: hickory-dns/hickory-dns
source_readme_sha: 492ff201f4ae3f10
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# hickory-dns/hickory-dns

> **Serveur, client et résolveur DNS** en Rust, pour opérateurs réseau et développeurs.

## Le problème
Les serveurs DNS écrits dans des langages à mémoire non sûre exposent à des failles critiques.

## Ce que ça fait vraiment
Fournit le binaire `hickory-dns` et des crates de protocole, serveur et résolution, avec DNSSEC, DNS-over-TLS, DNS-over-HTTPS et mises à jour dynamiques. Anciennement Trust-DNS.

## Comment c'est branché
```mermaid
flowchart TD
  bin["hickory-dns.rs"] --> srv["crates/server"]
  util["util/"] --> res["crates/resolver"]
  res --> net["crates/net"]
  srv --> net
  net --> proto["crates/proto"]
  fuzz["fuzz_targets"] --> proto
```

## Essayer
```bash
cargo build --release -p hickory-dns
cargo install --bin resolve hickory-util
resolve www.example.com.
```

## Coût et pièges
Gratuit ; Rust et un fournisseur cryptographique (aws-lc-rs ou ring) à choisir. La signature hors ligne des zones n'est pas prise en charge.

## Ce que ce n'est pas
Pas encore complet : le transfert incrémental de zone et NOTIFY manquent. La protection DDoS n'est annoncée que « jusqu'à un certain point ».

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : infrastructure réseau, à considérer seulement si tu écris en Rust et as besoin d'un résolveur intégré.

