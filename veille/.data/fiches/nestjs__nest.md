---
schema: 1
depot: nestjs/nest
source_readme_sha: a27e34d6342d31a1
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# nestjs/nest

> Framework TypeScript pour backends Node.js, avec modules et injection de dépendances, pour équipes qui veulent une structure.

## Le problème
Un backend Node grandit vite sans structure : validation, authentification et erreurs finissent éparpillées.

## Ce que ça fait vraiment
Fournit modules, injection de dépendances et un endroit défini pour validation, authentification et gestion d'erreurs. Tourne sur Express, Fastify ou `node:http`. Des paquets officiels couvrent bases de données, files, MCP, IA (`@nestjs/ai`), webhooks, OpenAPI. Une CLI génère le projet.

## Comment c'est branché
```mermaid
flowchart TD
  C["Client HTTP"] --> R["Route mapping : routes-mapper.ts"]
  R --> H["Exécution du handler"]
  H --> M["Conteneur de modules : module.ts"]
  M --> P["Instances de providers"]
  H --> A["Adaptateur HTTP : http-adapter.ts"]
```

## Essayer
```bash
npx @nestjs/cli new my-api
cd my-api
npm run start:dev
```

## Coût et pièges
Gratuit, MIT. Les outils qui n'émettent pas les métadonnées de décorateurs (comme `tsx`) laissent les dépendances injectées `undefined`. NestJS Observe est un service d'observabilité à part, gratuit jusqu'à 300 000 événements par mois.

## Ce que ce n'est pas
Pas un outil data/IA : c'est un cadre de backend web. Le support payant et la plateforme Observe sont des offres séparées.

## Alternatives
Express : plus minimal, aucun cadre imposé. Fastify : plus léger, utilisable comme adaptateur sous Nest.

## Pour toi
Surveiller : pertinent seulement si tu exposes des API en TypeScript ; un profil data/IA Python n'en a pas besoin.

