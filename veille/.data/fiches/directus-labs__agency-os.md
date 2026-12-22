---
schema: 1
depot: directus-labs/agency-os
source_readme_sha: e0ac588d1af4e2e0
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, Docker, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# directus-labs/agency-os

> **Modèle** complet de site, CRM et portail client pour agences numériques, sur Nuxt et Directus.

## Le problème
Une agence assemble souvent CRM, suivi de projet, facturation et site avec des outils séparés.

## Ce que ça fait vraiment
Site avec constructeur de pages et blog, CRM, propositions, tâches et factures.
Portail client authentifié avec paiement Stripe.
Backend Directus (PostgreSQL testé), frontend Nuxt, gabarit appliqué par CLI.

## Comment c'est branché
```mermaid
flowchart TD
  CMP["nuxt/components"] --> TYP["types/schema.ts"]
  CMP --> UT["utils"]
  TYP --> TPL["directus/template"]
  DC["docker-compose.yaml"] --> TPL
  RS["calculate-invoice.ts"] --> TPL
```

## Essayer
```bash
cd .directus
docker compose up
npx directus-template-cli@latest apply
pnpm i
pnpm dev
```

## Coût et pièges
Directus Cloud n'est gratuit que 14 jours. En auto-hébergement, pas de support sans licence Entreprise ; Stripe prélève ses frais.

## Ce que ce n'est pas
Pas un SaaS prêt à l'emploi : il faut l'installer, le configurer et l'héberger.
La licence MIT du dépôt ne couvre pas Directus.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer sauf si tu montes une activité de conseil : c'est un outil de gestion d'agence, sans volet data ou IA.

