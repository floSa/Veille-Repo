---
schema: 1
depot: rochacbruno/py2rs
source_readme_sha: 64352f588c129732
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante]
verdict: surveiller
---

# rochacbruno/py2rs

> **Aide-mémoire** pour les développeurs Python qui apprennent Rust, publié en ligne avec mdBook.

## Le problème
Un habitué de Python cherche l'équivalent Rust de ses réflexes et le trouve mal dans la documentation générale.

## Ce que ça fait vraiment
Présente un guide de référence en chapitres.
D'après le code, le chapitre 13 compare des recettes, dont un application web, appuyées par un petit projet Cargo.
Lecture en ligne sur rochacbruno.github.io/py2rs.

## Comment c'est branché
```mermaid
flowchart TD
  A["book/book.toml"] --> B["book/src/SUMMARY.md"]
  B --> E["chapter-1"]
  B --> G["chapter-14"]
  B --> H["chapter-13/hello-world.md"]
  H --> J["examples/src/main.rs"]
```

## Essayer
Aucune commande documentée. Lire le livre en ligne.

## Coût et pièges
Gratuit. Licence AGPL-3.0 : attention à la reprise d'extraits dans un projet.
README très court : profondeur et fraîcheur du contenu non vérifiables.

## Ce que ce n'est pas
Pas un cours complet de Rust ni une référence officielle.

## Alternatives
- py2go (353.solutions) : la source d'inspiration, pour Go.

## Pour toi
À surveiller : passerelle rapide si tu dois écrire des extensions Rust pour du code Python data, à compléter par une vraie documentation.

