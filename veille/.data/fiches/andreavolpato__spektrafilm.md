---
schema: 1
depot: andreavolpato/spektrafilm
source_readme_sha: f750b4a97b7ddd33
ecrite_le: 2026-12-22
nature: outil
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# andreavolpato/spektrafilm

> **Simulateur physique** de photographie argentique à partir de données spectrales de pellicules.

## Le problème
Les filtres « look argentique » imitent l'apparence sans modéliser le comportement réel des films et des papiers.

## Ce que ça fait vraiment
Part d'une image linéaire ou RAW, simule négatif, tirage et scan à partir de profils JSON tirés des fiches constructeur, avec coupleurs, grain et halo. Fournit une interface napari, une API Python et un générateur de LUT avec contrôle qualité et configuration OCIO.

## Comment c'est branché
```mermaid
flowchart TD
  A["spektrafilm_gui/app.py"] --> B["runtime/api.py"]
  B --> C["pipeline.py"]
  C --> D["stages/filming.py"]
  D --> E["stages/printing.py"]
  E --> F["stages/scanning.py"]
  G["data/profiles"] --> D
  H["lut_creator/cli.py"] --> B
```

## Essayer
```bash
uvx --python 3.13 --from git+https://github.com/andreavolpato/spektrafilm.git spektrafilm
spektrafilm-lut list film
```

## Coût et pièges
Python 3.13, pas la dernière version. Environ 10 secondes pour 6 mégapixels, export pleine résolution très lent. Contrôles peu documentés, affichage napari sans gestion des couleurs.

## Ce que ce n'est pas
Pas un produit fini : projet du soir et du week-end, API mouvante. Le code est GPLv3, les profils et LUT JSON en CC BY-SA, et les LUT ne se revendent pas.

## Alternatives
- vkdt : implémentation Vulkan du modèle, plus rapide.
- ART : pont par LUT vers un développeur RAW existant.

## Pour toi
À surveiller : bel exemple de modélisation physique avec tests de régression, mais sans usage direct en IA ou MLOps.

