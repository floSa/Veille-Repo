---
schema: 1
depot: formbricks/formbricks
source_readme_sha: 048c85541d709d33
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, licence copyleft, licence à clauses commerciales]
verdict: surveiller
---

# formbricks/formbricks

> **Plateforme de sondages auto-hébergeable pour recueillir des retours dans applications et sites.**

## Le problème
Recueillir des avis utilisateurs par un outil propriétaire livre les données à un tiers.

## Ce que ça fait vraiment
Éditeur sans code, modèles, sondages par lien, e-mail, site ou application avec ciblage, collaboration et intégrations (Slack, Notion, n8n). Application Next.js avec PostgreSQL via Prisma.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["apps/web"] --> DB["packages/database"]
  WEB --> SUR["packages/surveys"]
  SUR --> UI["packages/survey-ui"]
  WEB --> AZ["authzed"]
  HELM["charts/formbricks"] --> WEB
  DK["docker-compose.dev.yml"] --> WEB
```

## Essayer
```bash
pnpm install
pnpm go
```

## Coût et pièges
Cœur sous AGPLv3 ; `apps/web/modules/ee` est sous licence Enterprise avec clé payante. La pile locale compte de nombreux services Docker.

## Ce que ce n'est pas
Pas libre dans son intégralité, ni revendable en marque blanche. Les contributions de code sont acceptées à titre exceptionnel.

## Alternatives
Aucune nommée avec un dépôt dans le README.

## Pour toi
Solution pour collecter un retour humain sur un produit IA en gardant les données, au prix d'une pile à exploiter.

