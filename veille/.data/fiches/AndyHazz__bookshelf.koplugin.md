---
schema: 1
depot: AndyHazz/bookshelf.koplugin
source_readme_sha: 2c412f43ad5887f7
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# AndyHazz/bookshelf.koplugin

> **Un écran d'accueil façon étagère pour la liseuse logicielle KOReader.**

## Le problème
Le navigateur de fichiers de KOReader n'est pas pensé pour flâner dans une bibliothèque.

## Ce que ça fait vraiment
Affiche les livres en grille de couvertures, en liste ou en tranches.
Range par séries, auteurs, genres, collections ou dossiers.
Montre couverture, résumé, note et progression.
Ouvre aux catalogues en ligne, thèmes et micro-modules.

## Comment c'est branché
Schéma d'après la documentation du dépôt, sans appels vérifiés dans le code.
```mermaid
flowchart TD
  K["KOReader"] --> M["main.lua"]
  M --> S["lib/bookshelf_sources.lua"]
  S --> F["lib/bookshelf_filter.lua"]
  S --> O["lib/bookshelf_opds_source.lua"]
  S --> V["lib/bookshelf_view_mode.lua"]
  V --> B["lib/bookshelf_book_repository.lua"]
```

## Essayer
Aucune commande documentée. Dézipper `bookshelf.koplugin.zip` dans le dossier des plugins puis redémarrer KOReader.

## Coût et pièges
Gratuit ; des packs de thèmes payants existent sur Ko-fi.
Demande KOReader v2025.08 minimum et le plugin Cover browser actif.

## Ce que ce n'est pas
Ce n'est pas une liseuse autonome ni un gestionnaire de bibliothèque sur ordinateur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer côté travail : c'est un confort de lecture, sans rapport avec la data ou l'IA.

