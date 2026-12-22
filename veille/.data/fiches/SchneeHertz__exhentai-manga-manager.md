---
schema: 1
depot: SchneeHertz/exhentai-manga-manager
source_readme_sha: 942871f4ba55ea36
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# SchneeHertz/exhentai-manga-manager

> **Gestionnaire** de bureau pour classer et lire des mangas téléchargés depuis ExHentai, contenu adulte.

## Le problème
Une grande collection locale sans étiquettes est impossible à parcourir.

## Ce que ça fait vraiment
Indexe un dossier (dossiers, zip, rar, 7z), extrait les couvertures, récupère les étiquettes sur ExHentai, permet recherche, analyse d'étiquettes et lecture intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.js"] --> FL["fileLoader/index.js"]
  I --> DB["modules/database.js"]
  FL --> Z["zip.js et archive.js"]
  I --> P["preload.js"]
  P --> V["App.vue"]
  V --> R["InternalViewer.vue"]
  R --> M["manga_reader en Rust"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. L'accès à ExHentai suppose un compte sur ce site ; contenu réservé aux adultes et droits d'auteur incertains.

## Ce que ce n'est pas
Ne fournit aucun manga. Peu d'intérêt hors de cette source de métadonnées.

## Alternatives
non documenté

## Pour toi
À ignorer : loisir à contenu adulte, sans usage professionnel.

