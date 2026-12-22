---
schema: 1
depot: leleo886/leleo-home-page
source_readme_sha: 0d67cd2baf3276fc
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# leleo886/leleo-home-page

> **Page personnelle en Vue et Vuetify, configurable par un seul fichier, documentée en chinois.**

## Le problème
Créer une page de présentation avec projets et compétences sans la coder de zéro.

## Ce que ça fait vraiment
Affiche avatar, compétences, projets, fond d'écran et musique.
Tout se règle dans `config.js` ou par la variable `VITE_CONFIG`.
Déploiement sur Vercel ou Cloudflare Pages.

## Comment c'est branché
```mermaid
flowchart TD
  H["index.html"] --> M["src/main.js"]
  M --> A["src/App.vue"]
  C["src/config.js"] --> A
  A --> R["hoemright.vue"]
  R --> T["tabs"]
  T --> P["polarchart.vue"]
```

## Essayer
```bash
git clone https://github.com/leleo886/leleo-home-page.git
cd leleo-home-page
npm install
npm run dev
```

## Coût et pièges
Gratuit (MIT). Les domaines `.vercel.app` peuvent être inaccessibles en Chine continentale.
La priorité entre `config.js` et variable d'environnement diffère entre Vercel et Cloudflare.

## Ce que ce n'est pas
Pas un CMS ni un blog.
Une variable JSON mal formatée casse l'affichage.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : modèle de vitrine web, sans apport data ou IA.

