---
schema: 1
depot: ageitgey/face_recognition_models
source_readme_sha: 72b22dc640efa17e
ecrite_le: 2026-12-22
nature: modèle
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# ageitgey/face_recognition_models

> **Fichiers de modèles** dlib empaquetés pour la bibliothèque Python face_recognition.

## Le problème
La bibliothèque face_recognition a besoin de poids pré-entraînés volumineux. Les distribuer dans un paquet à part évite de les gérer à la main.

## Ce que ça fait vraiment
Le paquet contient quatre fichiers de modèles dlib et des fonctions dans `__init__.py` qui renvoient leur chemin. Les modèles ont été créés par Davis King et placés dans le domaine public ou sous CC0 1.0.

## Comment c'est branché
```mermaid
flowchart TD
  setup["setup.py"] --> init["__init__.py : chemins"]
  init --> resnet["dlib_face_recognition_resnet_model_v1.dat"]
  init --> mmod["mmod_human_face_detector.dat"]
  init --> s5["shape_predictor_5_face_landmarks.dat"]
  init --> s68["shape_predictor_68_face_landmarks.dat"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Dernier push en 2022. Les conditions de collecte des données d'entraînement ne sont pas documentées ici.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de reconnaissance faciale : seuls les poids sont fournis, le code de détection est dans `face_recognition`.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer en direct : c'est une dépendance de face_recognition, sans entretien récent, et tout usage facial demande un cadre juridique.

