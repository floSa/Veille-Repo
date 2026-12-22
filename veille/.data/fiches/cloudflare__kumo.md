---
schema: 1
depot: cloudflare/kumo
source_readme_sha: a016b2051aae258c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# cloudflare/kumo

> Bibliothèque de composants React accessibles de Cloudflare, pour développeurs d'applications web.

## Le problème
Gérer clavier, focus et attributs ARIA à la main sur chaque composant est long et source d'erreurs.

## Ce que ça fait vraiment
Composants React construits sur Base UI, dont les primitives sont réexportées.
Une CLI interroge la documentation des composants.
Le monorepo contient aussi le site de docs Astro, un plugin Figma et des contrôles visuels en CI.

## Comment c'est branché
```mermaid
flowchart TD
  K["packages/kumo"] --> D["packages/kumo-docs-astro"]
  K --> F["packages/kumo-figma"]
  D --> S["kumo-screenshot-worker"]
  K --> VR["ci/visual-regression"]
  K --> RP["ci/reporters"]
  CS[".changeset"] --> VS["ci/versioning"]
```

## Essayer
```bash
pnpm add @cloudflare/kumo
pnpm add react react-dom @phosphor-icons/react
npx @cloudflare/kumo ls
npx @cloudflare/kumo doc Button
```

## Coût et pièges
Gratuit, MIT. Suppose React ; le plugin Figma demande un jeton Figma pour la synchronisation optionnelle.

## Ce que ce n'est pas
Pas utilisable hors React.
Pas un framework d'application : seulement des composants et leur style.

## Alternatives
- Base UI : si vous voulez les primitives sans la couche de style de Cloudflare.

## Pour toi
À surveiller : la CLI de documentation aide un agent codeur, mais le front n'est pas ton cœur de métier.

