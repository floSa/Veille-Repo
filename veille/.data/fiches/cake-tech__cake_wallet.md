---
schema: 1
depot: cake-tech/cake_wallet
source_readme_sha: ffb3ea0bd4470738
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# cake-tech/cake_wallet

> **Portefeuille crypto** non dépositaire et multidevises, pour particuliers sur mobile et ordinateur.

## Le problème
Confier ses clés à une plateforme fait perdre la maîtrise de ses fonds. Gérer Monero, Bitcoin et autres chaînes demande sinon plusieurs applications.

## Ce que ça fait vraiment
Application Flutter pour Android, iOS, macOS et Linux, avec Monero, Bitcoin, Ethereum, Litecoin, Solana, Tron et d'autres. Elle intègre échange, achat et vente, choix des nœuds et connexions par Tor. Chaque chaîne est un paquet Dart qui implémente les contrats communs de `cw_core`. Les fournisseurs d'échange et de paiement sont branchés par adaptateurs.

## Comment c'est branché
```mermaid
flowchart TD
  A["main.dart"] --> B["di.dart"]
  B --> C["view_model"]
  C --> D["app_store.dart"]
  C --> E["wallet_creation_service.dart"]
  E --> F["wallet_base.dart"]
  G["cw_monero et cw_bitcoin"] --> F
  G --> H["proxy_wrapper.dart"]
```

## Essayer
Aucune commande dans le README : les binaires sont sur les magasins d'applications et les releases GitHub, la compilation est décrite dans `docs/builds/`.

## Coût et pièges
Application gratuite, mais les échanges et achats passent par des tiers avec leurs propres frais. La compilation demande des bibliothèques natives (Monero, Zcash, Decred) construites par scripts.

## Ce que ce n'est pas
Ni un service de garde ni une bibliothèque à intégrer ailleurs. Perdre ses clés, c'est perdre ses fonds. La confidentialité dépend aussi des nœuds et fournisseurs choisis.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : c'est un portefeuille grand public, sans apport pour un travail data ou MLOps.

