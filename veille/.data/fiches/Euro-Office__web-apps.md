---
schema: 1
depot: Euro-Office/web-apps
source_readme_sha: 0c588773d4d03d17
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node, Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# Euro-Office/web-apps

> **Interface web** des éditeurs de texte, tableur et présentation du serveur Euro-Office.

## Le problème
Un serveur de documents auto-hébergé a besoin d'éditeurs web personnalisables sans diverger de l'amont.

## Ce que ça fait vraiment
Construit les interfaces d'édition, d'enregistrement et d'export, dont PDF et Visio.
Un système de thèmes (`config.json`, LESS, logos) isole la marque du code.
Les valeurs suivent l'ordre variable d'environnement, fichier, puis défaut.
Traductions sur Hosted Weblate.

## Comment c'est branché
```mermaid
flowchart TD
COM["apps/common"] --> DOC["apps/documenteditor"]
COM --> SH["apps/spreadsheeteditor"]
COM --> PR["apps/presentationeditor"]
COM --> PDF["apps/pdfeditor"]
TH["theme/euro-office"] --> COM
UT["test/unit-tests"] --> COM
```

## Essayer
```bash
cd build
npm install
PRODUCT_VERSION=9.3.2 BUILD_ROOT=/path/to/output THEME=euro-office node scripts/build-pipeline.js
```

## Coût et pièges
`PRODUCT_VERSION` doit correspondre au SDK, sinon l'éditeur reste blanc.
AGPL-3.0 : un service modifié exposé au réseau doit publier ses sources.

## Ce que ce n'est pas
Pas la suite complète : il faut le Document Server.
La documentation du README est partielle et répétée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller seulement si tu cherches une édition bureautique auto-hébergée, car ce dépôt n'en est que le frontal.

