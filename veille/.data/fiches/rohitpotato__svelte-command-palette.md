---
schema: 1
depot: rohitpotato/svelte-command-palette
source_readme_sha: d84edddb05e87603
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# rohitpotato/svelte-command-palette

> **Palette de commandes clavier avec recherche floue pour les développeurs d'applications Svelte.**

## Le problème
Construire une palette type `Ctrl+K` accessible prend du temps.
Il faut gérer la recherche, les raccourcis, le focus et le mobile.

## Ce que ça fait vraiment
Composant Svelte 5 alimenté par une liste d'actions, avec recherche floue via Fuse.js.
Gère raccourcis, groupes, icônes, actions conditionnelles et état vide personnalisé.
Des méthodes de store ouvrent, ferment ou rejouent les actions depuis n'importe où.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/lib/index.ts"] --> PAGE["src/routes/+page.svelte"]
  KEYS["src/tinykeys.d.ts"] --> IDX
  THEME["src/store/themeStore.ts"] --> PAGE
  GEN["generateDocSnippets.js"] --> SNIP["command-palette.txt"]
  SNIP --> PAGE
  PW["playwright.config.ts"] --> SPEC["tests/command-palette.spec.ts"]
  SPEC --> PAGE
```

## Essayer
```bash
npm install svelte-command-palette
git clone https://github.com/rohitpotato/svelte-command-palette.git
npm install
npm run dev
npm test
```

## Coût et pièges
Gratuit. La version 2 exige Svelte 5 et casse l'API ; pour Svelte 3 ou 4, installer `svelte-command-palette@1.2.1`.

## Ce que ce n'est pas
Ce n'est pas utilisable hors Svelte.
Les actions et leur effet restent entièrement à écrire.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu écris un front en Svelte : c'est un composant d'interface sans rapport avec un travail data ou IA.

