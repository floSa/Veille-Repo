---
schema: 1
depot: hiddify/Hiddify-Manager
source_readme_sha: 99f595dc7918317a
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# hiddify/Hiddify-Manager

> **Panneau multi-utilisateur** de proxys contre la censure, à installer sur son serveur.

## Le problème
Monter et gérer à la main plusieurs protocoles de contournement de censure est technique.

## Ce que ça fait vraiment
Installe Xray, SingBox, WARP et un proxy Telegram, avec plus de 20 protocoles.
Gère utilisateurs, quotas de temps et de trafic, plusieurs domaines et administrateurs.
Sauvegarde toutes les six heures et se met à jour seul.
Optimisé pour la Chine, la Russie et l'Iran.

## Comment c'est branché
```mermaid
flowchart TD
  IN["scripts/install.sh"] --> AP["apply_configs.sh"]
  PN["services/panel/app.py"] --> DB["services/mysql"]
  FW["services/firewall"] --> HA["services/haproxy"]
  AP --> XR["services/xray"]
  HA --> XR
  HA --> HC["services/hiddify-core"]
```

## Essayer
Aucune commande documentée dans le README : les tutoriels sont sur le site du projet.

## Coût et pièges
Serveur à ta charge, Ubuntu 22.04 testé. Fermer les ports autres que 22, 80 et 443.
La légalité dépend du pays.

## Ce que ce n'est pas
Pas un VPN hébergé clé en main ni une garantie d'indétectabilité.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : infrastructure anti-censure, hors du champ data et MLOps.

