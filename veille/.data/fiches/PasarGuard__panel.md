---
schema: 1
depot: PasarGuard/panel
source_readme_sha: fa0cae2e2f3d5cc9
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# PasarGuard/panel

> **Panneau web** de gestion de comptes proxy, pour administrateurs de serveurs de contournement de censure.

## Le problème
Gérer à la main des centaines de comptes proxy, leurs quotas et leurs dates d'expiration devient vite ingérable.
Répartir la charge sur plusieurs serveurs complique encore la configuration.

## Ce que ça fait vraiment
Backend FastAPI avec tableau de bord React, API REST, CLI et bot Telegram.
Gère des utilisateurs sur Xray-core et WireGuard : VLESS, VMess, Trojan, Shadowsocks, Hysteria2.
Limites de trafic, d'expiration et d'appareils, liens d'abonnement et QR codes.
Plusieurs nœuds et plusieurs administrateurs avec droits distincts.

## Comment c'est branché
```mermaid
flowchart TD
  DASH["dashboard/src"] --> RTR["app/routers"]
  CLI["cli/"] --> RTR
  TG["app/telegram"] --> RTR
  MAIN["main.py"] --> FACT["app/app_factory.py"]
  FACT --> RTR
  RTR --> MODL["app/models"]
  MODL --> DBD["app/db"]
```

## Essayer
```bash
sudo bash -c "$(curl -fsSL https://github.com/PasarGuard/scripts/raw/main/pasarguard.sh)" @ install
pasarguard cli generate-temp-key
```

## Coût et pièges
Gratuit, mais il faut un serveur, un certificat SSL pour le tableau de bord et une base (SQLite à TimescaleDB).
Le script d'installation s'exécute en root depuis une URL distante : le lire avant.

## Ce que ce n'est pas
Ce n'est pas un VPN clé en main ni un fournisseur de serveurs.
L'exploitation d'un proxy peut être encadrée par la loi selon le pays. La licence AGPL oblige à publier les modifications d'un service exposé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est de l'administration de proxys, hors périmètre data et MLOps.

