---
schema: 1
depot: Rocketseat/frontend-challenge
source_readme_sha: 1f95c40f58b818d5
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# Rocketseat/frontend-challenge

> **Énoncé d'un test technique** front-end de recrutement, avec une petite API GraphQL d'appui.

## Le problème
Un recruteur a besoin d'un exercice commun pour évaluer des candidats front-end.

## Ce que ça fait vraiment
Demande un e-commerce de mugs et t-shirts avec catalogue paginé, filtres, recherche et panier.
Impose Next.js, TypeScript, styled-components et local storage.
Fournit une API GraphQL dont les données sont dans `api/db.js`.
La solution est à écrire par le candidat.

## Comment c'est branché
Schéma minimal d'après le code.
```mermaid
flowchart TD
  A["README.md"] --> C["api/db.js"]
  D["api/package.json"] --> C
  E["solution du candidat"] --> D
  F["yarn start"] --> D
```

## Essayer
```bash
cd api
yarn start
```

## Coût et pièges
Node et yarn. L'URL de secours sur Heroku n'est pas garantie.
Le dépôt n'a pas bougé depuis 2024.

## Ce que ce n'est pas
Pas une application ni un modèle de code.
Pas un cours : aucun corrigé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : exercice de recrutement front-end en portugais, qui n'apprend rien sur la data ou l'IA.

