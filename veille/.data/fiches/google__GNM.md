---
schema: 1
depot: google/GNM
source_readme_sha: c3379430378ad952
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# google/GNM

> Modèle 3D paramétrique de tête humaine et suite qui ajuste ce modèle à des images ou vidéos.

## Le problème
Reconstruire un visage en 3D avec identité, expressions et pose contrôlables, à partir d'une simple image ou vidéo.

## Ce que ça fait vraiment
GNM Head est un modèle statistique de tête (yeux, dents, langue inclus) avec backends NumPy, JAX, PyTorch et TensorFlow. GNM Prediction détecte des repères, puis un « fitter » optimise les paramètres du modèle par fonctions de perte. Rendu via Mitsuba.

## Comment c'est branché
```mermaid
flowchart TD
  A["models/model_loader.py"] --> B["predictors/landmarks.py, gmr.py"]
  B --> C["fitter/processors/pipeline.py"]
  C --> D["fitter/first_order_fitter.py"]
  D --> E["fitter/losses/"]
  D --> F["gnm_base.py"]
  F --> G["gnm_numpy / jax / pytorch"]
```

## Essayer
```bash
mamba create -n gnm python=3.12
mamba activate gnm
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"
```

## Coût et pièges
Python 3.12+, LLVM 15+ pour le rendu CPU (ou GPU CUDA), ffmpeg pour la vidéo, kagglehub en option pour les checkpoints. Licence Apache-2.0 du code ; licence des poids : non documentée dans l'extrait.

## Ce que ce n'est pas
Pas un générateur d'images : c'est un modèle paramétrique et un outil d'ajustement. Seuls la tête et la prédiction sont publiés ; le reste du corps est sur la feuille de route.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : base sérieuse (Google, Apache-2.0) pour de la vision 3D ou du suivi de visage, à tester si tu as ce besoin précis.

