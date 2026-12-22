---
schema: 1
depot: vadimdemedes/ink
source_readme_sha: 3916e0a81fa80aa9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# vadimdemedes/ink

> **Moteur de rendu React** pour construire des interfaces en ligne de commande.

## Le problème
Gérer à la main la disposition, les couleurs et les mises à jour d'un terminal devient vite fragile.

## Ce que ça fait vraiment
Des composants `<Text>` et `<Box>` avec mise en page Flexbox par Yoga.
Des hooks pour le clavier, le focus, la taille de fenêtre et l'animation.
Le README cite Claude Code, Gemini CLI et GitHub Copilot CLI parmi les utilisateurs.

## Comment c'est branché
```mermaid
flowchart TD
  R["render.ts"] --> I["ink.tsx"]
  I --> RC["reconciler.ts"]
  RC --> D["dom.ts"]
  D --> O["render-node-to-output.ts"]
  O --> L["log-update.ts"]
  IP["input-parser.ts"] --> H["use-input.ts"]
```

## Essayer
```bash
npm install ink react
npx create-ink-app my-ink-cli
```

## Coût et pièges
Gratuit. Demande Node et Babel pour le JSX. Le README documente la version à venir, pas forcément la version publiée sur npm.

## Ce que ce n'est pas
Pas utilisable depuis Python. Tout texte doit être dans un `<Text>`, et les PR entièrement générées par IA sont refusées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : la référence citée pour les CLI d'agents, à retenir si tu écris un outil agentique en TypeScript.

