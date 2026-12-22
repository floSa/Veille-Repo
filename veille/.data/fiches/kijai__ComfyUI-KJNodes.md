---
schema: 1
depot: kijai/ComfyUI-KJNodes
source_readme_sha: 9f9493fec728b782
ecrite_le: 2026-12-22
nature: extension
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# kijai/ComfyUI-KJNodes

> Collection de nœuds utilitaires et d'optimisation pour les utilisateurs de ComfyUI.

## Le problème
Les graphes ComfyUI deviennent illisibles et certaines manipulations d'images ou de masques manquent.

## Ce que ça fait vraiment
Ajoute des nœuds pour images, masques et vidéo, plus des fonctions de qualité de vie.
Les paires Set/Get évitent les longs fils, y compris à travers les sous-graphes.
Des extensions JavaScript apportent raccourcis, comparateur d'images et éditeur de courbes.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["__init__.py"] --> NODES["nodes.py"]
  INIT --> IMG["image_nodes.py"]
  INIT --> MASK["mask_nodes.py"]
  IMG --> UTIL["utility.py"]
  NODES --> SG["setgetnodes.js"]
  MASK --> SPL["spline_editor_canvas.js"]
```

## Essayer
```bash
pip install -r requirements.txt
```

## Coût et pièges
Gratuit, à cloner dans `custom_nodes` d'un ComfyUI existant.
La documentation se limite surtout aux infobulles des nœuds.

## Ce que ce n'est pas
Pas une application autonome ni un modèle.
L'auteur décrit un assemblage assez disparate, sans cohérence d'ensemble annoncée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À installer si tu construis des pipelines de génération d'images avec ComfyUI ; inutile sinon.

