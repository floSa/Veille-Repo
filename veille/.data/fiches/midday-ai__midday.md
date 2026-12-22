---
schema: 1
depot: midday-ai/midday
source_readme_sha: 9569c294fad00c6a
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [compte à créer, service tiers, clé d'API]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft, licence à clauses commerciales, dépend d'un SaaS]
verdict: surveiller
---

# midday-ai/midday

> **Gestion d'activité** pour indépendants : temps, factures, rapprochement de reçus et assistant financier.

## Le problème
Un indépendant jongle entre plusieurs outils pour le temps, les factures et les pièces comptables.

## Ce que ça fait vraiment
Suivi du temps, rapprochement automatique factures et transactions, coffre de documents, export CSV.
Un assistant répond sur les dépenses (Gemini et OpenAI cités).
La facturation est annoncée comme à venir dans le README.

## Comment c'est branché
```mermaid
flowchart TD
  DESK["apps/desktop"] --> DASH["apps/dashboard"]
  DASH --> API["apps/api"]
  API --> DB["packages/db"]
  API --> STORE["packages/app-store"]
  WORK["apps/worker"] --> JOBS["packages/jobs"]
  WORK --> DB
```

## Essayer
Aucune commande documentée ; la documentation de développement local est en cours.

## Coût et pièges
Auto-hébergement lourd : Supabase, Trigger.dev, Resend, Plaid ou GoCardLess, Typesense, etc. Un usage commercial renvoie à une licence à négocier.

## Ce que ce n'est pas
Pas un logiciel de comptabilité complet.
Pas un outil clé en main à héberger seul.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller comme exemple de monorepo TypeScript avec assistant IA, mais trop dépendant de services tiers pour être repris.

