---
schema: 1
depot: turboderp-org/exllamav3
source_readme_sha: cad8f3e362e35811
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: pip
prerequis: [GPU, version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# turboderp-org/exllamav3

> Bibliothèque d'inférence de LLM locaux sur GPU grand public, avec quantification EXL3.

## Le problème
Faire tourner de gros modèles sur une ou plusieurs cartes graphiques de bureau demande une quantification fine et un bon parallélisme.

## Ce que ça fait vraiment
Quantifie un modèle HF en EXL3 (variante de QTIP) à un débit de bits choisi, avec cache quantifié de 2 à 8 bits. Génère avec batching continu, décodage spéculatif, multimodal, parallélisme tenseur et expert, délestage CPU pour les MoE. TabbyAPI fournit une API compatible OpenAI.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Modèle HF"] --> B["convert.py (EXL3)"]
  B --> C["Modèle quantifié"]
  C --> D["exllamav3 (générateur)"]
  D --> E["examples/chat.py"]
  D --> F["TabbyAPI (API OpenAI)"]
```

## Essayer
```bash
pip install https://github.com/turboderp-org/exllamav3/releases/download/v1.7.0/exllamav3-1.7.0+cu132.torch2.13.0-cp313-cp313-linux_x86_64.whl
python convert.py -i <input_dir> -o <output_dir> -w <working_dir> -b <bitrate>
python examples/chat.py -m <input_dir> -mode <prompt_mode>
```

## Coût et pièges
GPU NVIDIA Turing (sm_75) ou plus récent, ou AMD RDNA sous ROCm ; les Instinct ne sont pas pris en charge. PyTorch n'est pas géré par pip : il faut choisir la roue correspondant à ta version de Python, torch et CUDA/ROCm. Le paquet PyPI compile et exige la chaîne CUDA. Le dossier de travail de conversion doit contenir une copie du modèle.

## Ce que ce n'est pas
Pas un serveur : c'est TabbyAPI qui joue ce rôle. Pas un outil d'entraînement.

## Alternatives
Aucune alternative nommée dans le README (il s'appuie sur QTIP et QuIP#).

## Pour toi
À adopter si tu sers des LLM sur GPU grand public : quantification éprouvée, intégration OpenAI via TabbyAPI, 152 issues ouvertes à surveiller.

