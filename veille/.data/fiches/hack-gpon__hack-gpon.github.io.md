---
schema: 1
depot: hack-gpon/hack-gpon.github.io
source_readme_sha: e65ab04bf8a8796b
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# hack-gpon/hack-gpon.github.io

> **Wiki communautaire** pour accéder et configurer des modules ONT fibre GPON, XGS-PON et EPON.

## Le problème
Les informations sur les boîtiers optiques des opérateurs sont dispersées et peu documentées.

## Ce que ça fait vraiment
Publie des fiches par matériel en Markdown, avec journaux série et ressources sur les standards.
La barre latérale est générée depuis le front matter par `pages.ts`.
Des composants Vue ajoutent calculateurs, vérificateurs CRC et listes de firmwares.

## Comment c'est branché
```mermaid
flowchart TD
  ONT["ont/"] --> PG[".vitepress/pages.ts"]
  XGS["ont-xgs/"] --> PG
  SD["ont/serial_dump"] --> MD[".vitepress/markdown.ts"]
  PG --> CFG[".vitepress/config.mts"]
  MD --> CFG
  CFG --> LY["theme/Layout.vue"]
  LY --> CP["theme/components"]
```

## Essayer
```bash
npm ci
npm run dev
npm run build
docker compose up
```

## Coût et pièges
Node 22 ou Docker. Modifier un ONT peut le rendre inutilisable ou enfreindre le contrat opérateur.
Fiches incomplètes selon la liste des tâches ouvertes.

## Ce que ce n'est pas
Pas un logiciel de modification ni une assistance officielle des fabricants.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : sujet de réseau fibre domestique, sans rapport avec la data ou le MLOps.

