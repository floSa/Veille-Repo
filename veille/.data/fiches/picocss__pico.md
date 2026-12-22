---
schema: 1
depot: picocss/pico
source_readme_sha: 3651c74fbf3127c8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [archivé]
verdict: ignorer
---

# picocss/pico

> **Framework CSS minimal** stylant le HTML sémantique, pour petits sites sans classes utilitaires.

## Le problème
Du HTML brut est peu lisible, et les gros frameworks CSS alourdissent une petite page.

## Ce que ça fait vraiment
Stylise les éléments HTML par défaut, en mode clair ou sombre, avec une version sans classes.
Des sources SCSS sont compilées par PostCSS en variantes de thèmes, normales et minifiées.

## Comment c'est branché
```mermaid
flowchart TD
  E["scss/pico.scss"] --> S["scss/_settings.scss"]
  E --> T["scss/themes"]
  E --> C["scss/components"]
  B["scripts/build-themes.js"] --> P["postcss.config.js"]
  P --> CSS["css/pico.css"]
  CSS --> MIN["css/pico.min.css"]
```

## Essayer
```bash
npm install @picocss/pico
```

## Coût et pièges
Gratuit, MIT, mais le nom et le logo ne le sont pas. Plus de correctifs : la 2.1.1 est la dernière.

## Ce que ce n'est pas
Pas un projet maintenu : dépôts archivés.
Pas de classes utilitaires ; les gros projets demandent du SCSS.

## Alternatives
Des forks communautaires sont mentionnés, sans nom.

## Pour toi
À ignorer pour un nouveau projet, car il est archivé ; le lien CDN reste pratique pour habiller un rapport HTML jetable.

