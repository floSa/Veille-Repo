---
schema: 1
depot: cloudflare/pingora
source_readme_sha: c9f36b77a923ae7d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# cloudflare/pingora

> **Cadre Rust** pour construire proxys et services réseau programmables, pour ingénieurs d'infrastructure.

## Le problème
Les proxys à configuration figée se plient mal à une logique maison.
Les écrire en C ou C++ expose aux erreurs mémoire.

## Ce que ça fait vraiment
Fournit des crates pour proxys HTTP/1 et 2, gRPC et websocket, avec TLS au choix.
Équilibrage de charge et bascule personnalisables, redémarrage sans coupure.
Cache mémoire avec verrou et limitation de débit dans des crates séparées.

## Comment c'est branché
```mermaid
flowchart TD
  C["Clients HTTP"] --> T["TLS"]
  T --> P["pingora-proxy"]
  P --> LB["pingora-load-balancing"]
  P --> L["pingora-limits"]
  P --> M["pingora-memory-cache"]
  LB --> O["Serveurs d'origine"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide de démarrage rapide.

## Coût et pièges
Rust 1.85 minimum, Clang et Perl 5 pour compiler. Linux est la cible principale, Windows préliminaire.
L'intégration du cache avec le proxy est expérimentale.

## Ce que ce n'est pas
Pas un proxy prêt à configurer : il faut écrire du Rust.
Le volume de requêtes cité vient de l'usage de l'auteur, pas du tien.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pertinent si tu dois écrire une passerelle d'inférence sur mesure en Rust, inutile sinon.

