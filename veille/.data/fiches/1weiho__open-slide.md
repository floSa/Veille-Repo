---
schema: 1
depot: 1weiho/open-slide
source_readme_sha: d48c43d47f918ab6
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# 1weiho/open-slide

> **Framework de présentations** en React, conçu pour être écrit par un agent de code.

## Le problème
Les agents produisent mal des fichiers de diapositives classiques.
Retoucher le résultat demande ensuite de tout redécrire.

## Ce que ça fait vraiment
Chaque page est un composant React sur un canevas 1920 × 1080.
Un panneau pilote Claude Code ou Codex depuis le navigateur, avec la sélection courante.
Commentaires dans le code, éditeur visuel, mode présentateur.
Exporte en HTML, PDF et PPTX.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["packages/cli : init"] --> CORE["packages/core : runtime et Vite"]
  SK[".claude/skills"] --> CORE
  CORE --> DEMO["apps/demo"]
  CORE --> WEB["apps/web"]
  CORE --> EXP["Export HTML, PDF, PPTX"]
```

## Essayer
```bash
npx @open-slide/cli init my-deck
cd my-deck
npm run dev
```

## Coût et pièges
Gratuit ; le panneau utilise ton abonnement ou ton accès Claude Code ou Codex existant.
Projet créé en avril 2026 : API à considérer comme mouvante.

## Ce que ce n'est pas
Pas un générateur autonome : sans agent, on écrit du React.
La fidélité de l'export PPTX n'est pas documentée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : à tester pour produire des decks avec ton agent, mais encore jeune et porté par une personne.

