---
schema: 1
depot: dfinity/ic-docutrack
source_readme_sha: 311d367de9157199
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# dfinity/ic-docutrack

> **Démonstrateur de partage de documents chiffrés** sur l'Internet Computer, pour développeurs de dapps.

## Le problème
Demander un document sensible à un tiers impose souvent de créer des comptes ou d'échanger des clés.

## Ce que ça fait vraiment
Permet de téléverser, partager, révoquer ou faire expirer l'accès à des documents.
Un lien suffit pour qu'un tiers sans compte dépose un fichier.
Le navigateur chiffre ; un canister Rust stocke les fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  ROUTES["routes Svelte"] --> SERV["lib/services"]
  SERV --> CRYPTO["lib/crypto.js"]
  SERV --> DECL["declarations"]
  DECL --> DID["service.did"]
  DID --> API["backend/src/api"]
  API --> MEM["src/memory.rs"]
```

## Essayer
```bash
dfx start --clean
npm install -g pnpm
pnpm install
dfx deploy
dfx deps pull
dfx deps deploy
```

## Coût et pièges
dfx et Node requis. Les clés vivent dans le localStorage : effacer le navigateur les fait perdre, et un autre navigateur ne lit rien.

## Ce que ce n'est pas
Ce n'est pas prêt pour des données sensibles : le README le déconseille explicitement.
Il n'y a pas de rotation des clés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : preuve de concept blockchain, à la gestion de clés trop faible pour des données réelles.

