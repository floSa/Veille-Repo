---
schema: 1
depot: Open-Dev-Society/OpenStock
source_readme_sha: dec0b603d1b90525
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [clé d'API, service tiers, Node]
cout: freemium
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# Open-Dev-Society/OpenStock

> **Application web de suivi boursier** auto-hébergeable, avec alertes et synthèses d'actualité.

## Le problème
Les plateformes de marché qui offrent suivi, graphiques et alertes sont souvent payantes.

## Ce que ça fait vraiment
Tableau de bord sur sept marchés, graphiques TradingView, liste de suivi et alertes par e-mail.
Données Finnhub, comptes Better Auth sur MongoDB, tâches de fond Inngest.
Résumé hebdomadaire rédigé par un modèle (Gemini, MiniMax ou Siray).

## Comment c'est branché
```mermaid
flowchart TD
  U["utilisateur"] --> S["SearchCommand.tsx"]
  S --> F["finnhub.actions.ts"]
  U --> A["auth.actions.ts"]
  A --> M["MongoDB"]
  A --> I["Inngest"]
  I --> Fn["functions.ts"]
  Fn --> E["nodemailer"]
```

## Essayer
```bash
git clone https://github.com/Open-Dev-Society/OpenStock.git
cd OpenStock
npm ci
npm run dev
```

## Coût et pièges
Clé Finnhub, MongoDB et `BETTER_AUTH_SECRET` requis ; Inngest, Gmail et clés IA en option. AGPL-3.0.

## Ce que ce n'est pas
Pas un courtier ni un conseil financier ; les données peuvent être retardées.
Le mode par défaut actualise les cours toutes les heures.

## Alternatives
non documenté

## Pour toi
À ignorer : produit de suivi boursier grand public, intéressant seulement comme exemple d'architecture Next.js.

