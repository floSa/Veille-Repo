---
schema: 1
depot: Adamant-im/adamant-im
source_readme_sha: 5d0716b266d63935
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Adamant-im/adamant-im

> **Messagerie décentralisée avec portefeuille crypto, pour utilisateurs soucieux de confidentialité.**

## Le problème
Les messageries courantes exigent un numéro de téléphone et dépendent d'un fournisseur unique qu'on peut bloquer.

## Ce que ça fait vraiment
Client web, Tor, Android et bureau d'une messagerie chiffrée sur la blockchain ADAMANT.
Intègre des portefeuilles ADM, BTC, ETH et autres, avec transferts dans la discussion.
Fonctionne avec plusieurs nœuds et peut être auto-hébergé.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.ts"] --> views["src/views"]
  views --> comps["src/components"]
  comps --> hooks["src/hooks"]
  hooks --> store["src/store"]
  store --> lib["src/lib - protocole"]
  vite["vite-config"] --> main
```

## Essayer
Aucune commande shell documentée dans l'extrait : publication possible par le workflow GitHub Pages ou avec les fichiers `deploy/nginx`.

## Coût et pièges
Gratuit. La phrase secrète est irrécupérable : la perdre fait perdre le compte et les fonds.

## Ce que ce n'est pas
Ce n'est pas un portefeuille avec récupération ni une messagerie avec support de comptes. Le dépôt ne contient que le client, pas la blockchain.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est une messagerie crypto sans rapport avec la data ou l'IA.

