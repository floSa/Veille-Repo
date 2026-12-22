---
schema: 1
depot: AnkioTomas/moon
source_readme_sha: 78a12a4bbb180f4c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# AnkioTomas/moon

> **Plugin KOReader qui ajoute bibliothèque, sources en ligne et aides de lecture.**

## Le problème
Sur liseuse, les livres viennent de plusieurs sources et les progrès restent dispersés entre appareils.

## Ce que ça fait vraiment
Ajoute à KOReader un bureau avec étagère unique (local, WebDAV, WeRead et sources en ligne), panneaux rapides, dictionnaire, explications IA et traduction bilingue. Progrès et notes sont gardés localement puis synchronisés. Documentation en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  ME["_meta.lua"] --> DK["desktop/"]
  DK --> UI["ui/"]
  DK --> FT["features/"]
  FT --> SR["source/"]
  FT --> AI["ai.lua"]
  SR --> UT["utils/"]
  TS["tests/"] --> FT
```

## Essayer
```bash
./tests/run.sh
```
Installation sans commande : copier `book.koplugin/` dans `plugins/` de KOReader.

## Coût et pièges
KOReader 2026.07 ou plus ; Kindle à débrider au préalable. Fonctions encore changeantes : conserver le dossier `.moon/` avant mise à jour. Les fonctions IA dépendent d'un service non détaillé dans le README.

## Ce que ce n'est pas
Ne remplace pas KOReader. La bibliothèque web est un autre dépôt, AnkioTomas/book.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu lis sur liseuse avec des sources chinoises : rien à en tirer côté data ou IA.

