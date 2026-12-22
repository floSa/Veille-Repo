---
schema: 1
depot: tldraw/tldraw
source_readme_sha: 1e35efa97844b084
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# tldraw/tldraw

> **Un SDK React pour bâtir des applications à canevas infini, avec primitives pour l'IA.**

## Le problème
Écrire un tableau blanc avec sélection, flèches, collaboration et export est un gros chantier.

## Ce que ça fait vraiment
Le composant fournit un éditeur de dessin et de diagrammes extensible, pilotable par une API.
La synchronisation multijoueur est auto-hébergeable.
Des kits de démarrage couvrent agents, workflows, chat et pipelines d'images.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> APP["TlaEditor.tsx"]
  APP --> ED["Editor Runtime"]
  ED --> CAN["DOM Canvas"]
  APP --> SYNC["sync-worker/worker.ts"]
  SYNC --> DB["SQLiteSyncStorage.ts"]
  LIC["License State"] --> ED
```

## Essayer
```bash
npm i tldraw
npx create-tldraw@latest
```

## Coût et pièges
Les kits de démarrage sont sous MIT, mais la licence du SDK n'est pas identifiée et le code gère un état de licence qui conditionne des fonctions : lire avant tout usage commercial.
Le développement local demande Node 20.

## Ce que ce n'est pas
Pas un outil de dessin prêt à installer : c'est une brique pour développeurs React.
Les fonctions IA sont des primitives ; le modèle reste à ta charge.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : intéressant pour une interface d'agent visuel ou d'annotation, à condition que la licence convienne.

