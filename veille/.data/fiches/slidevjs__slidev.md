---
schema: 1
depot: slidevjs/slidev
source_readme_sha: 77ecf5c459f086b8
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# slidevjs/slidev

> **Des diapositives écrites en Markdown, pour les développeurs qui présentent du code.**

## Le problème
Les outils de présentation classiques gèrent mal le code, les formules et le versionnement.

## Ce que ça fait vraiment
On écrit les diapositives en Markdown, Vite les sert avec rechargement instantané.
Coloration et code exécutable en direct, LaTeX, diagrammes Mermaid, composants Vue, mode présentateur, dessin et enregistrement.
Export en PDF, PNG ou PPTX ; une extension VS Code offre un aperçu.

## Comment c'est branché
```mermaid
flowchart TD
  MD["Markdown"] --> P["parser/core.ts"]
  CLI["node/cli.ts"] --> P
  CLI --> V["Vite"]
  V --> APP["App.vue"]
  APP --> R["routes.ts"]
  R --> PR["presenter.vue"]
  R --> EX["export.vue"]
```

## Essayer
```bash
npm init slidev
```

## Coût et pièges
Gratuit. Il faut Node 22.12 ou plus.

## Ce que ce n'est pas
Pas un éditeur graphique par glisser-déposer : il faut écrire du texte et parfois du Vue ou du CSS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter pour tes présentations techniques : formules, code et diagrammes vivent dans Git avec le projet.

