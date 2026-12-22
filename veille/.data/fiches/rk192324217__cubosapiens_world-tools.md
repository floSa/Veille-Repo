---
schema: 1
depot: rk192324217/cubosapiens_world-tools
source_readme_sha: ccd413366c8b5f2b
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# rk192324217/cubosapiens_world-tools

> **Collection d'outils et de jeux dans le navigateur**, ouverte aux contributions d'étudiants.

## Le problème
Les petits utilitaires en ligne sont dispersés et demandent souvent une inscription.

## Ce que ça fait vraiment
Regroupe des applications autonomes dans Applications/Tools et Applications/Games.
La plateforme est un monorepo Turborepo avec un frontend Next.js et une API Hono.
La plupart des mini-applications s'ouvrent avec Live Server.

## Comment c'est branché
```mermaid
flowchart TD
  D["turbo.json"] --> A["apps/web Next.js"]
  D --> B["apps/api Hono"]
  C["packages/shared"] --> A
  C --> B
  E["Applications/Tools"] --> A
  F["Applications/Games"] --> A
  A --> B
```

## Essayer
```bash
git clone https://github.com/rk192324217/cubosapiens_world-tools.git
npm install
npm run dev
```

## Coût et pièges
Node requis ; la pile annoncée inclut Cloudflare Workers et PostgreSQL. Projet lié à GSSoC 2026, avec de nombreuses issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas une suite d'outils d'IA aboutie.
Les « utilitaires IA » ne sont pas détaillés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : terrain d'entraînement pour contributeurs débutants, sans outil data identifié.

