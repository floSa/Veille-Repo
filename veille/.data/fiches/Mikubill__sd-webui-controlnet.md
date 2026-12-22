---
schema: 1
depot: Mikubill/sd-webui-controlnet
source_readme_sha: 3299158f220e3e51
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Mikubill/sd-webui-controlnet

> **Extension ControlNet** pour l'interface Stable Diffusion d'AUTOMATIC1111, destinée aux créateurs d'images.

## Le problème
Avec un simple prompt, on contrôle mal la composition, la pose ou les contours d'une image générée.

## Ce que ça fait vraiment
Extrait une carte de contrôle (profondeur, contours, pose) d'une image et l'injecte à la génération, sans fusion de modèles.
Propose plusieurs modes de poids, un mode « reference-only » et plusieurs ControlNet simultanés.
Accepte les modèles T2I-Adapter et expose une API.

## Comment c'est branché
```mermaid
flowchart TD
  UI["scripts/controlnet_ui"] --> PP["scripts/preprocessor"]
  PP --> ANN["annotator"]
  PP --> CLD["scripts/cldm.py"]
  MOD["models"] --> CLD
  IPA["scripts/ipadapter"] --> CLD
  API["scripts/api.py"] --> EXT["external_code.py"]
  EXT --> CLD
```

## Essayer
Installation par l'onglet « Extensions » de la WebUI, puis « Install from URL » avec l'adresse du dépôt ; aucune commande shell. L'API exige le lancement avec `--api`.

## Coût et pièges
GPU NVIDIA : 4 Go avec `--xformers` et mode Low VRAM. Modèles à télécharger séparément. Sans commit depuis août 2024.

## Ce que ce n'est pas
Pas autonome : il faut la WebUI d'AUTOMATIC1111.
Pas un modèle : les poids ne sont pas inclus.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un nouveau projet, car le dépôt stagne depuis plus d'un an et reste lié à une interface précise.

