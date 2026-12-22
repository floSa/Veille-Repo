---
schema: 1
depot: maajiko/Epay
source_readme_sha: 327793195e0c27e3
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# maajiko/Epay

> **Plateforme PHP** d'agrégation de paiements chinois pour développeurs et marchands.

## Le problème
Intégrer Alipay, WeChat, QQ et d'autres canaux demande autant d'intégrations.
Suivre commandes et règlements devient lourd.

## Ce que ça fait vraiment
Des pages d'entrée créent une commande, passent un contrôle de risque puis délèguent à un plugin de canal.
L'administration gère statistiques, versements et partage de revenus.
Signature RSA, liste noire et double authentification sont prévus.

## Comment c'est branché
```mermaid
flowchart TD
  S["submit.php"] --> C["common.php"]
  A["api.php"] --> C
  C --> P["Payment.php"]
  P --> R["RiskCheck.php"]
  P --> PL["plugins"]
  AD["admin"] --> P
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Comptes marchands requis ; aucune licence déclarée malgré l'annonce « open source ».
Le « paiement sans contrat » peut enfreindre les règles des fournisseurs.

## Ce que ce n'est pas
Ce n'est pas un prestataire de paiement agréé.
La sécurité annoncée n'est pas démontrée par le README.

## Alternatives
- v03413/bepusdt : plugin pour encaisser en USDT, complément plutôt qu'alternative.

## Pour toi
À ignorer : paiement sensible, sans licence et hors du domaine data.

