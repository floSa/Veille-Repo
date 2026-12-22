---
schema: 1
depot: LedgerHQ/ledger-live
source_readme_sha: 1f04c29df23216d0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# LedgerHQ/ledger-live

> **Applications compagnons** des portefeuilles matériels Ledger, sur desktop, mobile et en ligne de commande.

## Le problème
Un portefeuille matériel a besoin d'un logiciel pour gérer les actifs, mettre à jour le firmware et signer.

## Ce que ça fait vraiment
Contient Ledger Wallet Desktop (Electron), Mobile (React Native) et Wallet CLI, présenté comme adapté aux agents.
Héberge plus de 150 paquets npm, dont des modules par chaîne et les bibliothèques de dialogue avec les appareils.
Organisé en domaines et fonctionnalités, avec `libs` maintenu mais figé.

## Comment c'est branché
```mermaid
flowchart TD
  D["ledger-live-desktop"] --> F["features"]
  M["ledger-live-mobile"] --> F
  F --> Dom["domain"]
  Dom --> L["libs/ledger-live-common"]
  W["wallet-cli"] --> L
  L --> C["libs/coin-modules"]
  L --> J["libs/ledgerjs"]
```

## Essayer
```bash
mise install
pnpm i
```

## Coût et pièges
Code gratuit, mais l'usage réel demande un appareil Ledger. Monorepo très lourd avec pnpm, Nx et mise.

## Ce que ce n'est pas
Pas le firmware des appareils. Plusieurs paquets consommés vivent dans des dépôts voisins. Les nightlies Testflight sont réservées aux utilisateurs autorisés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour la data : intéressant seulement comme exemple de monorepo outillé pour les agents.

