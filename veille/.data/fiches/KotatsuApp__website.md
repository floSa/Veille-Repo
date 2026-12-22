---
schema: 1
depot: KotatsuApp/website
source_readme_sha: c3d91ee50663a67f
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, archivé, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# KotatsuApp/website

> **Site vitrine et documentation** de l'application de lecture Kotatsu, construit avec VitePress.

## Le problème
Une application a besoin d'un site pour ses téléchargements, notes de version et guides.

## Ce que ça fait vraiment
VitePress avec un thème Vue maison rend les pages Markdown.
Des fichiers de données alimentent les boutons de téléchargement, les journaux de changements et les traducteurs.
La configuration génère aussi les images de partage.

## Comment c'est branché
```mermaid
flowchart TD
C1["config/index.ts"] --> T1["theme/index.ts"]
T1 --> T2["Layout.vue"]
T2 --> T3["Home.vue"]
T3 --> T4["DownloadButtons.vue"]
D1["release.data.ts"] --> T4
D2["changelogs.data.ts"] --> P3["download/index.md"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Dépôt archivé, dernier push en novembre 2025.
GPL-3.0 à respecter en cas de réutilisation du thème.

## Ce que ce n'est pas
Pas l'application Kotatsu.
Le README ne contient qu'un titre.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un site archivé et non documenté.

