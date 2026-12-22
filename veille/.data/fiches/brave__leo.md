---
schema: 1
depot: brave/leo
source_readme_sha: ec082a9cee630d1e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# brave/leo

> **Système de design** de Brave (tokens, composants, icônes) pour construire ses interfaces.

## Le problème
Sans source commune, couleurs, typographie et composants divergent entre web, Android, iOS et code natif.

## Ce que ça fait vraiment
Transforme des tokens JSON exportés de Figma, via Style Dictionary, en variables CSS, configuration Tailwind, C++ (Skia), Java et Swift. Les composants Svelte sont empaquetés en web components et en wrappers React. Le thème clair ou sombre suit la préférence système ou l'attribut `data-theme`.

## Comment c'est branché
```mermaid
flowchart TD
  JSON["universal.tokens.json"] --> TT["transformTokens.ts"]
  TT --> OUT["build"]
  COMP["src/components"] --> SW["svelte-react.ts"]
  SW --> GEN["gen-react-bindings"]
  GEN --> OUT
  SB[".storybook"] --> COMP
```

## Essayer
```bash
pnpm run transform-tokens
```
La transformation s'exécute aussi à l'installation, y compris quand le paquet est une dépendance.

## Coût et pièges
Gratuit. Les composants exigent les variables CSS sur la page ; l'usage des tokens avec Figma passe par le plugin Design Tokens.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de composants neutre : elle est pensée pour les surfaces de Brave. La licence MPL-2.0 impose le partage des fichiers modifiés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf contribution à Brave : pour une interface de projet data, une bibliothèque généraliste sera plus adaptée ; la chaîne de tokens reste un bon exemple.

