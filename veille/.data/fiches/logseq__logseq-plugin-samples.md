---
schema: 1
depot: logseq/logseq-plugin-samples
source_readme_sha: 2abe7b7b5aa2d727
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# logseq/logseq-plugin-samples

> **Exemples commentés de plugins pour apprendre l'API de Logseq.**

## Le problème
Démarrer un plugin Logseq à partir de la seule référence d'API est lent.

## Ce que ça fait vraiment
Propose des plugins indépendants : commandes slash, thème, calendrier, minuteur Pomodoro, traducteur, sélecteur d'émojis, import de films IMDB. Chacun a son dossier et son README.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> HW["hello-world/index.js"]
  HW --> API["SDK @logseq/libs"]
  SC["slash-commands/index.js"] --> API
  JC["journals-calendar/App.vue"] --> API
  QP["query-playground/App.svelte"] --> API
  TP["logseq.mustache"] --> CSS["base16-themes/css"]
```

## Essayer
```bash
git clone https://github.com/logseq/logseq-plugin-samples
npm install && npm run build
```

## Coût et pièges
Node, npm et Logseq Desktop en mode développeur. Garder `@logseq/libs` à jour évite des échecs de chargement. L'exemple IMDB ne marche qu'avec les graphes DB.

## Ce que ce n'est pas
Ce n'est pas un jeu de plugins finis à usage quotidien ni la documentation d'API complète.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu utilises Logseq pour tes notes et veux l'étendre.

