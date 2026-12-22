---
schema: 1
depot: GaloisInc/flexdis86
source_readme_sha: f6f739f2714a7bd5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# GaloisInc/flexdis86

> **Désassembleur et assembleur x86** en Haskell, pour développeurs d'outils d'analyse binaire.

## Le problème
Décoder les instructions x86 à la main est long et sujet aux erreurs.

## Ce que ça fait vraiment
La table `optable.xml` est analysée en OpTable.
`Disassembler.hs` s'en sert pour décoder les octets.
L'assembleur permet de tester l'aller-retour.

## Comment c'est branché
```mermaid
flowchart TD
  X["data/optable.xml"] --> P["OpTable/Parse.hs"]
  P --> T["OpTable.hs"]
  T --> D["Disassembler.hs"]
  B["ByteReader.hs"] --> D
  D --> R["tests/Roundtrip.hs"]
  A["Assembler.hs"] --> R
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Demande un environnement Haskell ; l'usage n'est pas documenté.

## Ce que ce n'est pas
Pas un outil en ligne de commande documenté ni un décompilateur.

## Alternatives
Non documenté.

## Pour toi
À ignorer : analyse binaire en Haskell, hors du champ data et MLOps.

