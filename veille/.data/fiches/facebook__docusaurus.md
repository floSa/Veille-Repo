---
schema: 1
depot: facebook/docusaurus
source_readme_sha: c6800696de889e96
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# facebook/docusaurus

> **Générateur de sites** de documentation et de blog pour projets, à partir de Markdown.

## Le problème
Publier et maintenir une documentation versionnée et traduite demande un site qu'on ne veut pas coder.

## Ce que ça fait vraiment
Il transforme Markdown et MDX en pages React statiques, avec documentation, blog et pages d'accueil.
Plugins et thèmes étendent le site ; la traduction passe par Crowdin.

## Comment c'est branché
```mermaid
flowchart TD
  cli["cli.ts"] --> config["config.ts"]
  config --> plugins["plugins/init.ts"]
  plugins --> mdx["mdx-loader"]
  mdx --> bundler["docusaurus-bundler"]
  bundler --> ssg["ssgRenderer.ts"]
  theme["theme-classic"] --> bundler
  ssg --> out["HTML statique"]
```

## Essayer
```bash
npm init docusaurus@latest
```

## Coût et pièges
Gratuit sous MIT. Demande Node et un minimum de React pour personnaliser.

## Ce que ce n'est pas
Pas un CMS avec édition en ligne, ni un générateur de référence d'API Python à partir du code.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Une bonne option pour documenter une plateforme ML destinée à plusieurs équipes, si la chaîne Node ne te gêne pas.

