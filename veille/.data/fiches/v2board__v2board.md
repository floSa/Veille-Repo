---
schema: 1
depot: v2board/v2board
source_readme_sha: ec86730e5c1f1b27
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# v2board/v2board

> **Panneau web** Laravel de gestion d'abonnements, avec paiements et utilisateurs.

## Le problème
Vendre et suivre des abonnements à un service demande comptes, coupons et paiements.

## Ce que ça fait vraiment
Application Laravel avec contrôleurs, services et modèles.
Passerelles de paiement dans `app/Payments`, dont Alipay.
Tâches planifiées, interface d'administration et schéma SQL.
Le README ne détaille aucune fonction.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["public/index.php"] --> BOOT["bootstrap/app.php"]
  BOOT --> ROUTE["routes/web.php"]
  ROUTE --> HTTP["app/Http"]
  HTTP --> SERV["app/Services"]
  SERV --> MOD["app/Models"]
  SERV --> PAY["app/Payments"]
  MOD --> SQL["database/install.sql"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut PHP 7.3 ou plus, Composer, MySQL 5.5 ou plus et Redis. Dernier push en mars 2024, et PHP 7.3 n'est plus maintenu.

## Ce que ce n'est pas
Ce n'est pas un service prêt à l'emploi ni une solution documentée. Le README ne dit pas à quel service sont les abonnements.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : code ancien, peu documenté et sans rapport avec la data ou l'IA.

