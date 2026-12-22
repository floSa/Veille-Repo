---
schema: 1
depot: adrianhajdin/banking
source_readme_sha: e56d1e8309cd1618
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, compte à créer, clé d'API]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# adrianhajdin/banking

> **Application bancaire Next.js de démonstration, support d'un tutoriel vidéo.**

## Le problème
Apprendre à intégrer comptes bancaires et virements sans exemple complet est difficile.

## Ce que ça fait vraiment
Authentification Appwrite, liaison de comptes via Plaid, virements via Dwolla en bac à sable.
Tableau de bord, historique paginé et filtrable.
Certaines fonctions montrées contiennent des identifiants de bac à sable écrits en dur.

## Comment c'est branché
```mermaid
flowchart TD
  SIGN["sign-in/page.tsx"] --> AF["AuthForm.tsx"]
  AF --> UA["user.actions.ts"]
  PL["PlaidLink.tsx"] --> BA["bank.actions.ts"]
  PTF["PaymentTransferForm.tsx"] --> DW["dwolla.actions.ts"]
  UA --> APPW["appwrite.ts"]
  BA --> PLAID["plaid.ts"]
```

## Essayer
```bash
git clone https://github.com/adrianhajdin/banking.git
cd banking
npm install
npm run dev
```

## Coût et pièges
Trois comptes à créer (Appwrite, Plaid, Dwolla) et un fichier .env à remplir.

## Ce que ce n'est pas
Pas une banque ni un produit prêt pour de vrais fonds : c'est un projet pédagogique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : exercice web fintech sans dimension data ou IA.

