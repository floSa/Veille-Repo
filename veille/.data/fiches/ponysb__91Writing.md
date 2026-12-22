---
schema: 1
depot: ponysb/91Writing
source_readme_sha: e09d28ce007da973
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [archivé, mainteneur unique]
verdict: ignorer
---

# ponysb/91Writing

> **Atelier web** de roman assisté par IA, en chinois, avec chapitres, univers et objectifs.

## Le problème
Écrire un long roman avec un chatbot fait perdre la cohérence des personnages, du monde et des chapitres.

## Ce que ça fait vraiment
Gestion de romans et chapitres, continuation et polissage en flux, bibliothèque d'invites.
Construction d'univers, analyse d'ouvrages importés et suivi des objectifs de mots.
Application frontale Vue 3 : les données restent dans le navigateur, avec suivi des jetons consommés.

## Comment c'est branché
```mermaid
flowchart TD
  R["router/index.js"] --> W["Writer.vue"]
  W --> ST["stores/novel.js"]
  W --> API["services/api.js"]
  API --> P["Fournisseur IA"]
  API --> B["billing.js"]
  ST --> L["Données du navigateur"]
  BK["BackupManager.vue"] --> L
```

## Essayer
```bash
git clone https://github.com/ponysb/91Writing.git
cd 91-writer
pnpm install
pnpm dev
```

## Coût et pièges
Clé d'API au format OpenAI à fournir ; une version 0.7 ajoute aussi une API payante du projet. Le `cd 91-writer` du README ne correspond pas au nom cloné. Dépôt archivé.

## Ce que ce n'est pas
Pas de synchronisation cloud ni de modèle inclus. Une version commerciale est vendue à part.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : archivé et en chinois ; au mieux une source d'idées pour une interface d'écriture assistée.

