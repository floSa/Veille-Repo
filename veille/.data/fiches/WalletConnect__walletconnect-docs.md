---
schema: 1
depot: WalletConnect/walletconnect-docs
source_readme_sha: cc3f6885812c567f
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# WalletConnect/walletconnect-docs

> **Sources archivées** du site de documentation WalletConnect, construit avec Docusaurus.

## Le problème
Les développeurs d'applications web3 ont besoin de guides par plateforme pour connecter des portefeuilles.

## Ce que ça fait vraiment
Contient les pages par produit : AppKit, WalletKit, API et Cloud.
Des composants à onglets affichent le code par plateforme.
Les anciennes versions restent dans `versioned_docs`.

## Comment c'est branché
```mermaid
flowchart TD
  C["docusaurus.config.js"] --> S["sidebars.js"]
  S --> A["docs/appkit"]
  S --> W["docs/walletkit"]
  S --> P["docs/api"]
  C --> T["src/theme"]
  C --> V["vercel.json"]
```

## Essayer
```bash
pnpm install
pnpm start
```

## Coût et pièges
Gratuit, mais le dépôt est archivé depuis 2024 : les guides sont probablement périmés.

## Ce que ce n'est pas
Pas le SDK WalletConnect. Pas la source actuelle de leur documentation à retenir.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : documentation web3 archivée, sans intérêt data ou IA.

