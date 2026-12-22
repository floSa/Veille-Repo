---
schema: 1
depot: HiEventsDev/Hi.Events
source_readme_sha: 0d72c39d079c8d74
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, licence copyleft, licence à clauses commerciales]
verdict: surveiller
---

# HiEventsDev/Hi.Events

> Plateforme auto-hébergeable de billetterie et de gestion d'événements, pour organisateurs voulant garder leurs données.

## Le problème
Les billetteries en ligne prélèvent une commission par billet et conservent les données clients.

## Ce que ça fait vraiment
Événements ponctuels ou récurrents, billets payants, gratuits ou à paliers, codes promo, widgets intégrables.
Paiements versés sur votre compte Stripe, factures, remboursements, contrôle d'accès par caméra ou scanner.
API REST, webhooks, exports CSV. Frontend React, backend Laravel, PostgreSQL et Redis.

## Comment c'est branché
```mermaid
flowchart TD
  FE["Frontend Client React"] -->|REST_API| API["API Server Laravel"]
  API --> CTRL["API Controllers"]
  CTRL --> DS["Domain Services"]
  DS --> REPO["Repositories"]
  REPO --> DB[("Database")]
  DS --> STRIPE["Stripe Integration"]
  DS --> MAIL["Email Service"]
```

## Essayer
```bash
git clone https://github.com/HiEventsDev/hi.events.git
cd hi.events/docker/all-in-one
cp .env.example .env
echo "APP_KEY=base64:$(openssl rand -base64 32)" >> .env
echo "JWT_SECRET=$(openssl rand -base64 32)" >> .env
docker compose up -d
```

## Coût et pièges
AGPL-3.0 avec mention « Powered by Hi.Events » obligatoire ; la retirer demande une licence commerciale. Places réservées et vente sur place exigent une licence Enterprise en production ; Stripe prend ses frais.

## Ce que ce n'est pas
Pas entièrement libre : certaines fonctions sont sous licence Enterprise.
Pas un prestataire de paiement, Stripe reste nécessaire pour encaisser en ligne.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller seulement si tu organises des événements : aucun lien avec le travail data ou IA.

