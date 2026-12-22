---
schema: 1
depot: mahdiMGF2/mirzabot
source_readme_sha: 2627d3b05c1095f1
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# mahdiMGF2/mirzabot

> **Bot Telegram** pour vendre des abonnements VPN avec création automatique des configurations.

## Le problème
Vendre du VPN à la main impose de suivre paiements, comptes et renouvellements.
Chaque configuration doit être créée sur le panneau.

## Ce que ça fait vraiment
Le bot encaisse (carte, cryptomonnaies, passerelles iraniennes), crée les configurations sur 13 types de panneaux et gère les renouvellements.
Il inclut une Mini App Telegram, un panneau d'administration web, des revendeurs et des tâches cron.
La version Pro payante ajoute analyses et modules.

## Comment c'est branché
```mermaid
flowchart TD
  BOT["index.php"] --> PM["panels.php"]
  MINI["api/miniapp.php"] --> PM
  BOT --> PAY["payment/variza_webhook.php"]
  BOT --> SH["function.php"]
  PM --> VPN["panneaux VPN"]
  SH --> DB[("MySQL")]
  CRON["cronbot"] --> PM
```

## Essayer
```bash
curl -o install.sh -L https://raw.githubusercontent.com/mahdiMGF2/mirzabot/main/install.sh && bash install.sh
```

## Coût et pièges
Serveur Ubuntu vierge, domaine, jeton Telegram et panneau VPN ; script exécuté en root, à relire avant.
AGPL-3.0 ; documentation en persan.

## Ce que ce n'est pas
Ce n'est pas un serveur VPN : il pilote des panneaux existants.
La légalité de la revente dépend du pays.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : commerce de VPN, sans lien avec la data, avec des paiements à sécuriser toi-même.

