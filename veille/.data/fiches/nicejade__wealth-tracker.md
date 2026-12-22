---
schema: 1
depot: nicejade/wealth-tracker
source_readme_sha: 58a1b96107fd033d
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nicejade/wealth-tracker

> **Application auto-hébergée** qui suit le patrimoine d'un particulier, avec graphiques et conseils IA.

## Le problème
Les avoirs sont dispersés entre banques, paiements et placements, sans vue d'ensemble.

## Ce que ça fait vraiment
On saisit les soldes de chaque actif ; l'application trace l'évolution, classe par étiquettes et propose des conseils par IA. Client Svelte, API Fastify et base SQLite. Version bureau Electron, image Docker et mot de passe d'accès optionnel.

## Comment c'est branché
```mermaid
flowchart TD
  RT["routes/Index.svelte"] --> API["helper/apis.ts"]
  API --> IDX["server/src/index.ts"]
  IDX --> AU["middleware/auth.ts"]
  AU --> CT["controllers/records.ts"]
  CT --> MD["models/records.ts"]
  DK["desktop/src/main.ts"] --> IDX
```

## Essayer
```bash
docker run -d -p 8888:8888 -v "$(pwd)/data:/app/data" nicejade/wealth-tracker:latest
```

## Coût et pièges
Activer `ALLOW_PASSWORD` avant toute exposition. Les conseils IA passent par une API tierce. Google Analytics ne s'active que si vous renseignez une clé.

## Ce que ce n'est pas
Pas un logiciel de comptabilité ni de suivi des dépenses ligne par ligne. Les conseils ne valent pas un avis financier.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour la veille métier ; utile seulement pour un suivi personnel.

