---
schema: 1
depot: manna-harbour/miryoku
source_readme_sha: e8932cff0afdb9be
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# manna-harbour/miryoku

> Disposition de clavier ergonomique et minimale, pour les utilisateurs de claviers programmables.

## Le problème
Les dispositions classiques imposent de grands déplacements de doigts, surtout sur les petits claviers.

## Ce que ça fait vraiment
Le dépôt décrit les couches et le manuel de référence de la disposition. Les implémentations (QMK, ZMK, KMonad, KMK) vivent dans des dépôts séparés.

## Comment c'est branché
```mermaid
flowchart TD
  M["Miryoku"] --> L["data/layers"]
  M --> MP["data/mapping"]
  M --> R["docs/reference"]
  M --> Q["Miryoku QMK"]
  M --> Z["Miryoku ZMK"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, mais il faut un clavier compatible et un temps d'apprentissage.

## Ce que ce n'est pas
Ce n'est pas un firmware. Le README ne contient presque que des liens.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : ergonomie de clavier, sans lien avec votre métier.

