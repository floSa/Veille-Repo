---
schema: 1
depot: ltdrdata/ComfyUI-Impact-Pack
source_readme_sha: 052ed88a4183dcc2
ecrite_le: 2026-12-22
nature: extension
deploiement: pip
prerequis: [GPU, service tiers, version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# ltdrdata/ComfyUI-Impact-Pack

> **Pack de nœuds ComfyUI pour détecter et retoucher des zones d'images générées.**

## Le problème
Dans une image générée, visages et petits détails sortent souvent dégradés.

## Ce que ça fait vraiment
Des détecteurs (SAM, SAM2, ONNX, CLIPSeg) produisent des segments à partir d'une image ou d'une vidéo.
Les nœuds Detailer retraitent chaque segment puis le recollent.
S'ajoutent des opérations sur masques, de l'upscale itératif, des pipes et des wildcards de prompts.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["__init__.py"] --> PACK["impact_pack.py"]
  PACK --> CORE["core.py"]
  CORE --> DET["detectors.py"]
  DET --> SEGS["segs_nodes.py"]
  SEGS --> SAMP["impact_sampling.py"]
  PACK --> WILD["wildcards.py"]
  JS["js/impact-pack.js"] --> PACK
```

## Essayer
```bash
git clone https://github.com/ltdrdata/ComfyUI-Impact-Pack comfyui-impact-pack
cd comfyui-impact-pack
pip install -r requirements.txt
```

## Coût et pièges
Demande ComfyUI récent (0.3.63 ou plus) et en pratique un GPU.
Certains nœuds exigent d'autres packs, dont Impact Subpack pour les détecteurs Ultralytics ; les mises à jour cassent parfois d'anciens workflows.

## Ce que ce n'est pas
Pas une application autonome ni un modèle. L'installation automatique n'est plus prise en charge.

## Alternatives
- ComfyUI-Impact-Subpack : complément, et non remplaçant, pour les détecteurs YOLO.

## Pour toi
Pertinent si tu fais de la génération d'images avec ComfyUI ; sinon, rien à en tirer.

