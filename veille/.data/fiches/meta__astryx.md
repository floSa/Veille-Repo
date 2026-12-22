---
schema: 1
depot: meta/astryx
source_readme_sha: a8d4bd74d79a45ff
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

# meta/astryx

> **Design system React de Meta, avec composants, thèmes et CLI pensés pour développeurs et agents.**

## Le problème
Monter une interface cohérente demande d'assembler composants, thème et documentation. Les assistants de code devinent alors des API.

## Ce que ça fait vraiment
Fournit plus de 150 composants React typés, sept thèmes et des gabarits. On importe du CSS pré-compilé, sans plugin de build. La CLI documente les composants et génère du code ; `swizzle` copie le source d'un composant dans le projet. Un thème est un jeu de variables CSS.

## Comment c'est branché
```mermaid
flowchart TD
  DOC["apps/docsite"] --> CORE["packages/core"]
  CLI["packages/cli"] --> CORE
  LAB["packages/lab"] --> CORE
  CORE --> THM["packages/themes"]
  STO["apps/storybook"] --> LAB
  A11Y["internal/a11y-spec"] --> CORE
```

## Essayer
```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
```

## Coût et pièges
Exige React 19 ou plus. Projet annoncé en bêta, et les paquets de graphiques n'existent qu'en canary.

## Ce que ce n'est pas
Pas une solution pour Vue ou Svelte. Pas une bibliothèque de graphiques stable. StyleX reste en interne mais figure dans les dépendances à installer.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller pour habiller une application IA en React : la CLI lisible par les agents est utile, mais la bêta impose d'attendre.

