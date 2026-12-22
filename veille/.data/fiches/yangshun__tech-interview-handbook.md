---
schema: 1
depot: yangshun/tech-interview-handbook
source_readme_sha: 31b808a2c614995c
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# yangshun/tech-interview-handbook

> **Guide condensé** de préparation aux entretiens techniques, du CV à la négociation.

## Le problème
Les ingénieurs occupés n'ont pas le temps de faire des centaines d'exercices, et les conseils non algorithmiques sont épars.

## Ce que ça fait vraiment
Contenu rédigé : préparation au code, bonnes pratiques, fiches d'algorithmes par sujet, CV et questions comportementales.
Publié en site Docusaurus (`apps/website`).
Le monorepo contient aussi une application « portal » Next.js avec Prisma et authentification, d'après l'arbre des fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  website["apps/website"] --> blog["Blog Posts"]
  website --> pages["Content Pages"]
  ui["apps/portal components"] --> api["API Routes"]
  ui --> trpc["tRPC Endpoints"]
  api --> db[("Prisma")]
  trpc --> db
  api --> auth["NextAuth"]
```

## Essayer
Aucune commande documentée dans le README : on lit le site.

## Coût et pièges
Le contenu est gratuit, mais le README met en avant des cours payants (AlgoMonster, Design Gurus).

## Ce que ce n'est pas
La partie conception de systèmes n'est pas faite, et le front-end a été déplacé ailleurs. Rien de spécifique aux entretiens data ou ML.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Sans intérêt tant que tu ne passes pas d'entretiens, et même alors il couvre l'ingénierie logicielle générale plutôt que le ML.

