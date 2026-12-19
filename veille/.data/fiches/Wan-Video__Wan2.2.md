---
schema: 1
depot: Wan-Video/Wan2.2
source_readme_sha: 40222cb3a66cc89a
ecrite_le: 2026-12-19
nature: modèle
deploiement: autre
prerequis: [GPU, version de Python, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# Wan-Video/Wan2.2

> Modèles ouverts de génération vidéo (texte, image, parole, animation), pour qui dispose de GPU.

## Le problème
Générer de la vidéo de qualité avec des modèles ouverts demande des poids, du code d'inférence et du calcul distribué.

## Ce que ça fait vraiment
Code d'inférence et poids pour texte vers vidéo (A14B), image vers vidéo, texte-image vers vidéo (5B), parole vers vidéo (S2V-14B) et animation de personnage (Animate-14B). Architecture mixture d'experts à deux experts (bruit fort, bruit faible). Le modèle 5B produit du 720p à 24 images par seconde sur une carte 4090. Intégrations ComfyUI et Diffusers.

## Comment c'est branché
```mermaid
flowchart TD
  G["generate.py"] --> CF["wan/configs"]
  CF --> T2V["wan/text2video.py"]
  CF --> I2V["wan/image2video.py"]
  T2V --> M["wan/modules/model.py"]
  T2V --> T5["wan/modules/t5.py"]
  M --> VAE["wan/modules/vae2_2.py"]
```

## Essayer
```bash
git clone https://github.com/Wan-Video/Wan2.2.git
cd Wan2.2
pip install -r requirements.txt
huggingface-cli download Wan-AI/Wan2.2-T2V-A14B --local-dir ./Wan2.2-T2V-A14B
python generate.py --task t2v-A14B --size 1280*720 --ckpt_dir ./Wan2.2-T2V-A14B --offload_model True --convert_model_dtype --prompt "Two anthropomorphic cats in comfy boxing gear and bright gloves fight intensely on a spotlighted stage."
```

## Coût et pièges
Les modèles 14B demandent au moins 80 Go de VRAM en mono-GPU ; le 5B tient sur 24 Go (RTX 4090). Torch 2.4+ ; `flash_attn` s'installe en dernier. L'extension de prompt par DashScope demande une clé d'API.

## Ce que ce n'est pas
Pas un service prêt à l'emploi : il faut télécharger les poids et gérer le matériel. Les comparaisons « supérieur aux modèles fermés » viennent des auteurs.

## Alternatives
Wan2.1, version précédente du même projet, plus légère (modèle 1,3B).

## Pour toi
Surveiller : référence ouverte de génération vidéo, mais le coût GPU réserve l'usage à une machine dédiée.

