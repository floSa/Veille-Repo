---
schema: 1
depot: Comfy-Org/workflow_templates
source_readme_sha: c9cc97bfdd281f0a
ecrite_le: 2026-12-22
nature: dataset
deploiement: pip
prerequis: [service tiers, GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# Comfy-Org/workflow_templates

> **Modèles de workflows officiels ComfyUI**, et sous-graphes réutilisables, empaquetés en Python.

## Le problème
Monter un workflow de génération d'images ou de vidéo à partir de zéro est long, et les modèles nécessaires sont difficiles à retrouver.

## Ce que ça fait vraiment
Héberge des workflows JSON avec vignettes et des blueprints, distribués en paquets PyPI par type de média. Les workflows déclarent leurs modèles avec URL et empreinte. La CI valide schémas et manifestes. Un site Astro les présente.

## Comment c'est branché
```mermaid
flowchart TD
  T["templates/"] --> B["bundles.json"]
  BP["blueprints/"] --> B
  B --> C["packages/core"]
  C --> P["pyproject.toml"]
  V["scripts/validate"] --> T
  T --> S["site/ Astro"]
```

## Essayer
```bash
python scripts/sync/sync_bundles.py
python scripts/sync/sync_blueprints.py
npm run validate:comfyui-nodes
```

## Coût et pièges
Les workflows se lancent dans ComfyUI, avec des modèles lourds à télécharger et un GPU en pratique. Chaque modèle a sa propre licence. Oublier la synchronisation du manifeste fait échouer la CI.

## Ce que ce n'est pas
Pas ComfyUI ni les poids des modèles. Le dépôt ne génère rien seul.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller si vous faites de la génération d'images ou de vidéo : ce sont des points de départ officiels et reproductibles, sinon sans objet.

