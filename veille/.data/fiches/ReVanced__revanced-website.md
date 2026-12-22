---
schema: 1
depot: ReVanced/revanced-website
source_readme_sha: ab626bb6ccf5c289
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ReVanced/revanced-website

> **Code du site vitrine** de ReVanced, en Svelte, alimenté par l'API du projet.

## Le problème
Le projet ReVanced a besoin d'une page publique pour ses correctifs, ses contributeurs et son application.

## Ce que ça fait vraiment
Affiche les contributeurs, la liste des correctifs officiels, les moyens de don, les annonces et le téléchargement de ReVanced Manager.
Les données viennent de l'API ReVanced ; déploiement sur Cloudflare d'après l'architecture.

## Comment c'est branché
```mermaid
flowchart TD
  HOME["+page.svelte"] --> ORG["organisms"]
  DL["download/+page.server.ts"] --> API["lib/api"]
  API --> STO["lib/stores"]
  STO --> ORG
  ORG --> MOL["molecules"]
  MOL --> ATOM["atoms"]
```

## Essayer
```bash
git clone git@github.com:ReVanced/revanced-website.git
npm i
npm run dev
npm run build
```

## Coût et pièges
Gratuit ; Node.js et Git requis, plus un fichier `.env` copié de `.env.example`.

## Ce que ce n'est pas
Pas l'outil qui modifie les applications : seulement le site web.
Peu utile hors du projet ReVanced.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : site d'un projet tiers, au mieux un exemple de SvelteKit organisé en composants atomiques.

