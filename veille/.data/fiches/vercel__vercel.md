---
schema: 1
depot: vercel/vercel
source_readme_sha: 733ae1e66ef1537d
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# vercel/vercel

> **CLI et builders** pour déployer des applications web sur la plateforme Vercel.

## Le problème
Mettre en ligne une application et ses aperçus demande de configurer build, hébergement et CDN.

## Ce que ça fait vraiment
La CLI déploie un projet en déléguant à des builders propres à chaque framework.
Des runtimes Python et Rust fournissent l'exécution.
Le dépôt est un monorepo pnpm et turbo avec exemples et tests d'intégration.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["packages/cli"] --> BU["packages/build-utils"]
  NX["packages/next"] --> BU
  SB["packages/static-build"] --> BU
  BU --> PYR["python/vercel-runtime"]
  BU --> RS["crates/vercel_runtime"]
  API["api/frameworks.ts"] --> SB
```

## Essayer
```bash
npm i -g vercel
```

## Coût et pièges
Il faut un compte Vercel ; les tests d'intégration créent de vrais déploiements et exigent un jeton.
La facturation dépend des offres de la plateforme, non détaillée ici.

## Ce que ce n'est pas
Ce dépôt n'est pas la plateforme d'hébergement, seulement ses outils clients et builders.
Il ne permet pas de s'auto-héberger.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile pour publier vite une démo d'application IA, mais lie le déploiement à un service commercial.

