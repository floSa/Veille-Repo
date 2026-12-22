---
schema: 1
depot: Anankke/SSPanel-UIM
source_readme_sha: 6323a2062ef3e28f
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Anankke/SSPanel-UIM

> **Panneau PHP de gestion d'un service proxy commercial**, avec utilisateurs, nœuds et facturation.

## Le problème
Vendre un accès proxy à plusieurs utilisateurs demande comptes, quotas, paiements et suivi du trafic.

## Ce que ça fait vraiment
Gère utilisateurs, nœuds Shadowsocks, V2Ray, Trojan ou TUIC, et abonnements.
Paiements Alipay, PayPal, Stripe, Cryptomus ; notifications mail et bots.
Réponses aux tickets assistées par LLM.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["public/index.php"] --> R["app/routes.php"]
  R --> MID["Middleware"]
  MID --> CTRL["Controllers"]
  CTRL --> SERV["Services/Subscribe.php"]
  CTRL --> PAY["Gateway/Stripe.php"]
  CTRL --> MOD["Models/User.php"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation en ligne.

## Coût et pièges
Debian 11+, Nginx en HTTPS, PHP 8.2+, MariaDB ou MySQL (mode strict désactivé), Redis 7.
Les clés LLM et les passerelles de paiement sont à ta charge.

## Ce que ce n'est pas
Ce n'est pas un serveur proxy : les nœuds sont à part.
Vendre ce type d'accès est réglementé, voire interdit, selon les pays.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil d'exploitation d'un service proxy, hors champ data et risqué juridiquement.

