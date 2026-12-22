---
schema: 1
depot: cloudforet-io/console
source_readme_sha: 89749ceda589c51b
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# cloudforet-io/console

> **Console web** de la plateforme Cloudforet, avec son système de design Mirinae, pour ses opérateurs.

## Le problème
Les services backend de Cloudforet ont besoin d'une interface web.
Sans elle, on les pilote seulement par API.

## Ce que ça fait vraiment
Monorepo Turborepo : `apps/web` consomme Mirinae, `core-lib`, `utils` et `language-pack`.
Des storybooks documentent les composants, `deploy/helm` déploie.
La configuration JSON par environnement est fusionnée avec `default.json`, avec un mode mock des API.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["apps/web"] --> MIR["packages/mirinae"]
  WEB --> CORE["packages/core-lib"]
  WEB --> LNG["packages/language-pack"]
  MIR --> FND["packages/mirinae-foundation"]
  TURBO["turbo.json"] --> WEB
  HELM["deploy/helm"] --> WEB
```

## Essayer
```bash
npm install
npm run start:web
```

## Coût et pièges
Les services backend Cloudforet doivent tourner avant. La licence amcharts est un champ de configuration optionnel à vérifier selon l'usage.

## Ce que ce n'est pas
Pas un outil autonome : sans backend, la console n'affiche que des données simulées si on configure le mock.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf si tu exploites Cloudforet : c'est l'interface d'une plateforme, pas une brique data.

