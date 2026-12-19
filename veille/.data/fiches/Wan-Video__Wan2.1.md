---
schema: 1
depot: Wan-Video/Wan2.1
source_readme_sha: 3bdaca69aa116222
ecrite_le: 2026-12-19
nature: modèle
deploiement: autre
prerequis: [GPU, version de Python, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Wan-Video/Wan2.1

> Suite ouverte de modèles de génération vidéo (texte, image, VACE), avec un modèle 1,3B pour GPU grand public.

## Le problème
Les modèles de génération vidéo performants sont fermés ou exigent du matériel hors de portée.

## Ce que ça fait vraiment
Texte vers vidéo (14B et 1,3B), image vers vidéo, première-dernière image vers vidéo, VACE (création et édition vidéo) et texte vers image. Le 1,3B demande 8,19 Go de VRAM et produit 5 secondes en 480p sur RTX 4090 en environ 4 minutes. Démos Gradio, intégrations ComfyUI et Diffusers. Le README fourni est tronqué à la section d'efficacité.

## Comment c'est branché
```mermaid
flowchart TD
  G["generate.py"] --> T2V["wan/text2video.py"]
  G --> I2V["wan/image2video.py"]
  G --> VC["wan/vace.py"]
  T2V --> DIT["wan/modules/model.py"]
  T2V --> T5["wan/modules/t5.py"]
  DIT --> FS["wan/distributed/fsdp.py"]
```

## Essayer
```bash
git clone https://github.com/Wan-Video/Wan2.1.git
cd Wan2.1
pip install -r requirements.txt
huggingface-cli download Wan-AI/Wan2.1-T2V-14B --local-dir ./Wan2.1-T2V-14B
python generate.py --task t2v-1.3B --size 832*480 --ckpt_dir ./Wan2.1-T2V-1.3B --offload_model True --t5_cpu --sample_shift 8 --sample_guide_scale 6 --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage."
```

## Coût et pièges
Torch 2.4+, poids à télécharger. Le 14B demande un GPU lourd. Prompts en chinois recommandés pour première-dernière image. L'extension de prompt par DashScope exige une clé d'API.

## Ce que ce n'est pas
Pas le dernier modèle : Wan2.2 en est la mise à niveau. Le 1,3B en 720p est moins stable qu'en 480p.

## Alternatives
Wan2.2, successeur du même projet, avec architecture mixture d'experts.

## Pour toi
Ignorer au profit de Wan2.2, sauf si tu n'as qu'un petit GPU et vises le 1,3B en 480p.

