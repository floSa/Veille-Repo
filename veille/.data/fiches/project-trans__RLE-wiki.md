---
schema: 1
depot: project-trans/RLE-wiki
source_readme_sha: 4779e4bf19473131
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# project-trans/RLE-wiki

> **Wiki en chinois sur la vie au quotidien des personnes trans et de genres divers.**

## Le problème
Les conseils sur la vie sociale pendant une transition sont dispersés.

## Ce que ça fait vraiment
Pages Markdown classées sous `docs/` : campus, admission, style, études à l'étranger, voix et santé.
Site VitePress publié sur Cloudflare Pages avec un thème partagé par l'organisation.

## Comment c'est branché
```mermaid
flowchart TD
  A["docs/campus"] --> F[".vitepress/config.ts"]
  B["docs/admission"] --> F
  E["docs/others"] --> F
  F --> G["theme/index.ts"]
  I["docs/public"] --> K["Cloudflare Pages"]
  F --> K
```

## Essayer
```bash
pnpm update @project-trans/vitepress-theme-project-trans@prerelease
```

## Coût et pièges
Site en construction, pages incomplètes.
La production utilise une version du thème différente de celle du dépôt.

## Ce que ce n'est pas
Pas un avis médical.
Pas un logiciel réutilisable.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer côté travail : contenu communautaire en chinois, sans lien avec la donnée ou l'IA.

