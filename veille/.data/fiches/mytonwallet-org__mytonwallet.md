---
schema: 1
depot: mytonwallet-org/mytonwallet
source_readme_sha: 1e9fe751c6f6d2d7
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# mytonwallet-org/mytonwallet

> **Portefeuille crypto multichaîne** en auto-conservation, sur web, mobile, bureau et Telegram.

## Le problème
Gérer des actifs sur plusieurs chaînes oblige à jongler entre applications.

## Ce que ça fait vraiment
Envoi, réception, échanges et staking sur onze blockchains, avec support Ledger.
Un agent en langage naturel prépare les actions, que l'utilisateur confirme.
Le cœur web est empaqueté pour Electron, iOS et Android.

## Comment c'est branché
```mermaid
flowchart TD
  VITE["vite.config.ts"] --> COMP["src/components"]
  COMP --> GLO["src/global"]
  GLO --> API["src/api"]
  API --> UT["src/util"]
  DEP["deploy"] --> IOS["mobile/ios"]
  DEP --> ANDR["mobile/android"]
```

## Essayer
```bash
cp .env.example .env
npm ci
npm run dev
```

## Coût et pièges
Des frais de chaîne et de prestataires d'achat s'appliquent. La clé perdue ne se récupère pas via l'éditeur.
Certains scripts d'agent supposent un dépôt voisin `agent`.

## Ce que ce n'est pas
Ce n'est pas un service de garde.
Les chiffres d'utilisateurs et de sécurité sont des déclarations de l'éditeur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un portefeuille crypto, hors du champ data et IA.

