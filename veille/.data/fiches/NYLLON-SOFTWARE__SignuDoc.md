---
schema: 1
depot: NYLLON-SOFTWARE/SignuDoc
source_readme_sha: c409ca3c66efb2c5
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# NYLLON-SOFTWARE/SignuDoc

> Application de signature électronique auto-hébergée sur Vercel, alternative à DocuSign pour une organisation.

## Le problème
DocuSign facture par utilisateur et par enveloppe, et héberge vos accords chez lui.

## Ce que ça fait vraiment
Téléversement d'un PDF, placement de champs, jusqu'à 25 signataires, liens de signature sans compte, rappels, modèles, envoi en masse par CSV, API et webhooks. Le PDF final et son certificat d'audit portent un sceau PAdES ; l'audit est chaîné par hachage. SSO OpenID Connect, double authentification, sauvegardes quotidiennes.

## Comment c'est branché
```mermaid
flowchart LR
  U["Expéditeur"] --> N["Next.js 16 sur Vercel Functions"]
  N --> D["Neon Postgres"]
  N --> B["Vercel Blob : PDF privés"]
  N --> E["Resend : emails"]
  N --> C["Cron Vercel : rappels, sauvegardes"]
  S["Signataire"] --> N
```

## Essayer
```bash
npm install
cp .env.example .env
npm run db:start   # Postgres in Docker, with the schema applied
npm run dev        # SignuDoc at http://localhost:3000
```

## Coût et pièges
Gratuit jusqu'à environ 250 documents par mois sur les offres gratuites Vercel, Neon et Resend ; Vercel Hobby est limité à un usage non commercial (Pro à 20 $ par mois). En local : Node.js 24 et Docker. Un dépassement bloque le service sans facturer.

## Ce que ce n'est pas
Pas de Word, un seul PDF par enveloppe, pages de signature en anglais, aucune intégration native. Pas de signature avancée ou qualifiée eIDAS sans prestataire payant, non testé en réel.

## Alternatives
DocuSign est le produit auquel le README se compare : plus complet (intégrations, SMS, vérification d'identité), mais facturé par siège.

## Pour toi
À ignorer : application métier de signature, hors du périmètre data / IA / MLOps, et dépendante de comptes Vercel, Neon et Resend.

