---
schema: 1
depot: tailwindlabs/tailwindcss-typography
source_readme_sha: f9e87918c9fb2a74
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# tailwindlabs/tailwindcss-typography

> **Plugin Tailwind officiel** qui met en forme du HTML non maîtrisé, issu de Markdown ou d'un CMS.

## Le problème
Tailwind remet les styles à zéro : un article rendu depuis Markdown s'affiche sans hiérarchie ni espacement. Écrire ces styles à la main pour chaque balise est long.

## Ce que ça fait vraiment
Ajoute des classes `prose` avec cinq tailles (`prose-sm` à `prose-2xl`) et cinq gammes de gris. Gère le mode sombre par `prose-invert`. Des modificateurs ciblent chaque élément (titres, liens, images, code) et `not-prose` isole un bloc. Les thèmes de couleur se définissent en variables CSS.

## Comment c'est branché
```mermaid
flowchart TD
  STYLES["src/styles.js"] --> INDEX["src/index.js"]
  UTILS["src/utils.js"] --> INDEX
  INDEX --> TYPES["src/index.d.ts"]
  ITEST["src/index.test.js"] --> INDEX
  TWCFG["demo/tailwind.config.js"] --> INDEX
  TWCFG --> DARK["demo/pages/dark.js"]
  DARK --> MDX["demo/components/MarkdownSample.mdx"]
```

## Essayer
```bash
npm install -D @tailwindcss/typography
```
Puis ajouter `@plugin "@tailwindcss/typography";` après l'import Tailwind dans le CSS principal.

## Coût et pièges
Gratuit. La configuration diffère entre Tailwind v3 (`tailwind.config.js`) et v4 (`@plugin`), et l'ordre des modificateurs empilés est inversé. Impossible d'imbriquer un `prose` dans un bloc `not-prose`.

## Ce que ce n'est pas
Ce n'est pas un moteur Markdown : il style le HTML, il ne le produit pas. Il ne sert à rien sans Tailwind. La largeur maximale intégrée surprend, `max-w-none` la retire.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À garder sous le coude si tu affiches des rapports ou des sorties de LLM en Markdown dans une interface Tailwind, sinon sans objet.

