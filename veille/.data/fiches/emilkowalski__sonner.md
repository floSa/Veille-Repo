---
schema: 1
depot: emilkowalski/sonner
source_readme_sha: d4312d8755e5fc7d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# emilkowalski/sonner

> **Composant React de notifications toast, au style volontairement imposé.**

## Le problème
Écrire ses propres notifications temporaires, avec empilement et animations, prend du temps.

## Ce que ça fait vraiment
On place `<Toaster />` une fois, puis on appelle `toast()` partout. Un état central alimente le rendu avec hooks, icônes et styles. Une petite application Next.js sert aux tests Playwright.

## Comment c'est branché
```mermaid
flowchart TD
  I["src/index.tsx"] --> S["src/state.ts"]
  I --> H["src/hooks.tsx"]
  I --> A["src/assets.tsx"]
  I --> C["src/styles.css"]
  P["test/src/app/page.tsx"] --> I
```

## Essayer
```bash
npm install sonner
npx skills add https://github.com/emilkowalski/skills --skill ask-sonner
```

## Coût et pièges
Gratuit. Réservé aux applications React.

## Ce que ce n'est pas
Pas une bibliothèque d'interface complète. Le style est orienté, avec une personnalisation détaillée hors du README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Bon réflexe pour un démonstrateur IA en React qui doit signaler la fin d'une tâche, sans enjeu au-delà.

