---
schema: 1
depot: imsyy/vitepress-theme-curve
source_readme_sha: fba00f44aa8a99a4
ecrite_le: 2026-12-22
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# imsyy/vitepress-theme-curve

> **Thème de blog** VitePress en chinois, conçu d'abord pour l'usage de son auteur.

## Le problème
Le thème par défaut de VitePress vise la documentation, pas un blog personnel avec archives et catégories.

## Ce que ça fait vraiment
Les Markdown de `posts` et `pages` deviennent un site statique avec pagination et pages intégrées. La configuration passe par `themeConfig.mjs`. Seul le système de commentaires Artalk est pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  conf["config.mjs"] --> init["init.mjs"]
  conf --> theme["theme : App.vue"]
  posts["posts/"] --> theme
  pages["pages/"] --> theme
  vercel["vercel.json"] --> pkg["package.json"]
```

## Essayer
```bash
pnpm install
pnpm build
```

## Coût et pièges
Dépôt archivé, avec une configuration que l'auteur juge peut-être incomplète. La documentation est en chinois.

## Ce que ce n'est pas
Ce n'est pas un thème maintenu ni généraliste : une réécriture en Nuxt était annoncée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : thème archivé, à éviter pour un blog technique neuf.

