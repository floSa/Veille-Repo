---
schema: 1
depot: FreeBSD-Ask/FreeBSD-Ask
source_readme_sha: 15e3e01943b032c1
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# FreeBSD-Ask/FreeBSD-Ask

> **Livre libre en chinois sur FreeBSD, de l'installation au noyau.**

## Le problème
La documentation FreeBSD en chinois manque d'un parcours complet et suivi.

## Ce que ça fait vraiment
Chapitres Markdown numérotés : installation, réseau, ZFS, pare-feu, jails, IA.
Publié en site VitePress, avec versions PDF et EPUB.

## Comment c'est branché
```mermaid
flowchart TD
  C1["chapitres de base"] --> SU["SUMMARY.md"]
  C2["ZFS et pare-feu"] --> SU
  C3["chapitres IA"] --> SU
  SU --> CF[".vitepress/config.mts"]
  CF --> LY["theme/Layout.vue"]
  FL["annexes"] --> SU
```

## Essayer
Aucune commande documentée : lecture en ligne ou en PDF et EPUB.

## Coût et pièges
Quatrième édition en cours, structure instable ; langue chinoise.
CC BY 4.0, avec des parties reprises de la documentation FreeBSD sous sa propre licence.

## Ce que ce n'est pas
Pas la documentation officielle du projet FreeBSD.
Pas une version finale.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : tes environnements d'entraînement tournent sous Linux, et le texte est en chinois.

