---
schema: 1
depot: foostan/crkbd
source_readme_sha: 9ba3885f169fa28f
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# foostan/crkbd

> **Plans matériels du clavier scindé Corne, à fabriquer soi-même, avec guides de montage.**

## Le problème
Fabriquer un clavier scindé demande circuits, plaques, boîtier et instructions cohérents.

## Ce que ça fait vraiment
Publie les circuits KiCad, les fichiers de fabrication, les plaques et les boîtiers STEP.
Décline un clavier 3x6 à décalage en colonnes avec 3 touches de pouce, pour switches Cherry MX ou Kailh Choc.
Fournit des guides de montage en japonais et en anglais.

## Comment c'est branché
```mermaid
flowchart TD
  lib["pcbs/common"] --> cherry["corne-cherry v4"]
  lib --> choco["corne-chocolate v4"]
  cherry --> fab["fichiers JLCPCB"]
  choco --> fab
  cad["cases STEP"] --> print["impression 3D"]
  docs["docs"] --> user(("Monteur"))
  fab --> user
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Composants, circuits et boîtier à acheter ; licence CC-BY-4.0.
La v4 peut se bloquer sous interférences électromagnétiques, souvent un téléphone proche.

## Ce que ce n'est pas
Pas un clavier vendu assemblé, ni un firmware.
Les versions v4 à souder ne sont pas encore publiées.

## Alternatives
Aucune alternative nommée dans le README ; Helix y est cité comme base de conception.

## Pour toi
À ignorer pour le métier : c'est un projet de fabrication matérielle, intéressant à titre personnel seulement.

