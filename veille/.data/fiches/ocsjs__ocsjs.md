---
schema: 1
depot: ocsjs/ocsjs
source_readme_sha: 4b8a986e6f3cc60e
ecrite_le: 2026-12-23
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# ocsjs/ocsjs

> **Userscript** qui automatise les cours en ligne chinois et répond aux questions, pour étudiants.

## Le problème
Les plateformes de cours imposent visionnages et questionnaires répétitifs.
Le script vise à les faire à la place de l'étudiant.

## Ce que ça fait vraiment
Un script par plateforme appelle le worker du cœur, qui résout chaque question avec le résolveur adapté.
Les réponses viennent d'un wrapper de sources externes.
Un déchiffreur de polices lit le texte masqué.

## Comment c'est branché
```mermaid
flowchart TD
  B["scripts/src/projects/cx.ts"] --> W["core/worker/worker.ts"]
  Z["scripts/src/projects/zhs.ts"] --> W
  W --> Q["core/worker/question.resolver.ts"]
  Q --> R["core/worker/resolvers"]
  Q --> A["core/answer-wrapper"]
  Z --> F["scripts/src/utils/font-decrypt"]
```

## Essayer
Aucune commande documentée. Le README renvoie vers https://docs.ocsjs.com.

## Coût et pièges
Script gratuit ; le coût éventuel des sources de réponses n'est pas documenté.
Son usage enfreint probablement les règles des plateformes et de l'établissement : risque de sanction.

## Ce que ce n'est pas
Pas un outil d'apprentissage : il contourne le travail demandé.
Le README tient en deux lignes et ne documente rien sur la fiabilité.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil de triche sur des plateformes chinoises, sans usage dans un travail data ou IA.

