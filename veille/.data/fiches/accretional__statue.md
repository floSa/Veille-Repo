---
schema: 1
depot: accretional/statue
source_readme_sha: 7dfc4ef24fad5ec6
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# accretional/statue

> **Générateur de sites statiques en Markdown bâti sur SvelteKit, pour blogs et documentation.**

## Le problème
Monter un site de contenu avec recherche demande d'assembler plusieurs outils.

## Ce que ça fait vraiment
Les fichiers `.md` de `content/` deviennent des pages.
Recherche plein texte intégrée (Pagefind), thèmes, composants et plusieurs gabarits.
Le résultat se déploie depuis `build/` sur un hébergeur statique.

## Comment c'est branché
```mermaid
flowchart TD
  M["Markdown content"] --> C["content-processor.js"]
  R["routes du gabarit"] --> C
  R --> CFG["site.config.json"]
  R --> CO["components"]
  CO --> S["Search.svelte"]
  R --> OUT["site statique"]
```

## Essayer
```bash
npm i && npm run build && npm run preview
```
La commande d'initialisation du projet n'apparaît pas dans l'extrait fourni.

## Coût et pièges
Gratuit (MIT). Node requis ; les hébergements statiques gratuits suffisent.

## Ce que ce n'est pas
Pas un CMS avec interface d'administration, malgré le nom interne « CMS ».
Pas de rendu dynamique côté serveur documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si tu veux un site de documentation en Svelte : rien de spécifique à la donnée.

