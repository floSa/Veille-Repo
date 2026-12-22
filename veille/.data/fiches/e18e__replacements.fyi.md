---
schema: 1
depot: e18e/replacements.fyi
source_readme_sha: b275eca73db65750
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: surveiller
---

# e18e/replacements.fyi

> **Catalogue web** des paquets npm remplaçables par des alternatives natives ou plus légères.

## Le problème
Des dépendances npm obsolètes alourdissent les projets sans qu'on le remarque.

## Ce que ça fait vraiment
Permet de chercher les remplacements du projet module replacements.
Analyse un `package.json` pour repérer les paquets concernés.
Expose aussi une route `llms.txt`.
Site SvelteKit déployé sur Cloudflare et testé avec Playwright.

## Comment c'est branché
```mermaid
flowchart TD
A1["+page.svelte"] --> B1["PackageSearch.svelte"]
A2["package-json/data.remote.ts"] --> B2["package-json-scan.ts"]
B2 --> B3["utils.ts"]
C1["vite.config.ts"] --> C2["wrangler.jsonc"]
C3["tests/app.e2e.ts"] --> A1
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, sans compte.
Les données viennent du dépôt module replacements : les corrections s'y font.

## Ce que ce n'est pas
Pas un outil de correction automatique.
Ne concerne que npm.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller si tu maintiens un frontal JavaScript, pour élaguer les dépendances ; inutile pour du Python.

