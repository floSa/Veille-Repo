---
schema: 1
depot: wealthfolio/wealthfolio
source_readme_sha: 8054c3bfeed85c2f
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# wealthfolio/wealthfolio

> **Suivi de patrimoine** local : investissements, dépenses et simulations, pour particuliers soucieux de confidentialité.

## Le problème
Les agrégateurs en ligne gardent tes données financières sur leurs serveurs.

## Ce que ça fait vraiment
Calcule les rendements pondérés dans le temps et par les flux, gère budgets et objectifs.
Assistant IA avec modèle local ou ta clé, et accès des agents par MCP.
Applications de bureau et mobiles, ou serveur web auto-hébergé ; système d'extensions.

## Comment c'est branché
```mermaid
flowchart TD
  FE["apps/frontend"] --> TA["apps/tauri"]
  FE --> SV["apps/server"]
  TA --> CO["crates/core"]
  SV --> CO
  CO --> ST["crates/storage-sqlite"]
  CO --> AI["crates/ai"]
  AI --> AT["crates/agent-tools"]
```

## Essayer
```bash
docker pull wealthfolio/wealthfolio:latest
pnpm install --frozen-lockfile
pnpm tauri dev
```

## Coût et pièges
Gratuit en saisie manuelle et CSV ; synchronisation bancaire Connect sur abonnement.
En mode web, définir WF_SECRET_KEY et un mot de passe ou OIDC.

## Ce que ce n'est pas
Pas un courtier : la synchronisation est en lecture seule et optionnelle.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : bon modèle d'application locale avec MCP audité, et outil personnel si tu investis.

