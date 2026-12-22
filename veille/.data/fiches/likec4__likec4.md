---
schema: 1
depot: likec4/likec4
source_readme_sha: df7a1ff8f2c034e4
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# likec4/likec4

> **Langage de modélisation** d'architecture qui génère des diagrammes à jour depuis du code.

## Le problème
Les schémas dessinés à la main divergent vite du système réel.
C4 et ses outils imposent une notation parfois trop rigide.

## Ce que ça fait vraiment
Un DSL, inspiré de C4 et Structurizr, décrit éléments, relations et niveaux imbriqués personnalisables.
La CLI prévisualise, construit un site et exporte en Mermaid, PlantUML, D2, Draw.io, Markdown ou JSON.
Extension VS Code et serveur MCP pour les clients IA.

## Comment c'est branché
```mermaid
flowchart TD
  G["like-c4.langium"] --> LS["Language server"]
  LS --> MB["model-builder.ts"]
  MB --> CM["LikeC4Model.ts"]
  CM --> VC["compute-view.ts"]
  VC --> GV["GraphvizLayoter.ts"]
  GV --> RD["ReactLikeC4.tsx"]
  MCP["MCP server"] --> LS
```

## Essayer
```bash
npx likec4 start
```

## Coût et pièges
Gratuit, licence MIT ; il faut Node. La mise en page passe par Graphviz, natif ou WASM.
Le DSL est propre à l'outil : le modèle est à maintenir à la main.

## Ce que ce n'est pas
Il ne déduit pas l'architecture de votre code : vous la décrivez.
Ce n'est pas un éditeur de dessin libre.

## Alternatives
Structurizr : inspiration directe, notation C4 plus stricte.

## Pour toi
À surveiller : documenter un pipeline ML en texte versionné, interrogeable par un agent via MCP, mérite un essai.

