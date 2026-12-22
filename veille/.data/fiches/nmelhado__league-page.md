---
schema: 1
depot: nmelhado/league-page
source_readme_sha: 7f1d83a9e28ecb0f
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# nmelhado/league-page

> **Modèle SvelteKit de site pour une ligue de fantasy football sur Sleeper.**

## Le problème
L'application Sleeper n'offre pas de page d'histoire et de records pour sa ligue.

## Ce que ça fait vraiment
Interroge l'API Sleeper pour classements, matchs, drafts, transactions et palmarès.
Ajoute fiches de managers, constitution et blog via Contentful.
Se configure en éditant `leagueInfo.js`.

## Comment c'est branché
```mermaid
flowchart TD
  LI["leagueInfo.js"] --> HF["helperFunctions"]
  HF --> LD["leagueData.js"]
  LD --> ST["stores.js"]
  ST --> RT["src/routes"]
  AX["src/routes/api"] --> RT
  RT --> CP["src/lib composants"]
```

## Essayer
```bash
npm install
npm run dev
npm run docker-run
```

## Coût et pièges
Déploiement gratuit annoncé sur Vercel ; le blog demande un compte Contentful et des clés.

## Ce que ce n'est pas
Projet non officiel, sans valeur hors Sleeper.
Pas un outil d'analyse prédictive.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : gabarit de site sportif, sans apport data au-delà d'appels à une API.

