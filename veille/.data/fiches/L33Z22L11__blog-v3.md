---
schema: 1
depot: L33Z22L11/blog-v3
source_readme_sha: d34c48d3d60ee78a
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# L33Z22L11/blog-v3

> **Blog personnel Nuxt 4 réutilisable comme thème, pour développeurs front.**

## Le problème
Monter un blog statique soigné avec flux, liens d'amis et recherche demande beaucoup d'assemblage.

## Ce que ça fait vraiment
Thème « Clarity » : articles Markdown via Nuxt Content, flux Atom et OPML, statistiques, commentaires Twikoo, script d'initialisation. Déploiement statique sur Vercel, Netlify, Cloudflare ou EdgeOne. Documentation en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  CT["content/"] --> APP["app/"]
  APP --> SRV["server/api et routes"]
  BC["blog.config.ts"] --> APP
  NX["nuxt.config.ts"] --> APP
  APP --> DIST["pnpm generate vers dist"]
  RD["redirects.json"] --> APP
```

## Essayer
```bash
pnpm i
pnpm init-project
pnpm dev
pnpm generate
```

## Coût et pièges
Node 22.19+, 24.11+ ou 26+. `init-project` efface tout le dossier `content` : sauvegarder avant. Les articles de l'auteur sont sous CC BY-NC-SA, à ne pas republier.

## Ce que ce n'est pas
Pas un thème clé en main : blog très personnalisé, aux changements parfois cassants, qui exige des compétences front.

## Alternatives
- it985/hugo-theme-clarity : portage Hugo en cours.
- acanyo/theme-clarity : portage pour Halo.
- jkjoy/theme-clarity : portage pour Typecho.

## Pour toi
À ignorer : un générateur plus simple suffit à un blog technique data.

