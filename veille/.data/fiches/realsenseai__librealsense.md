---
schema: 1
depot: realsenseai/librealsense
source_readme_sha: ce142fde4fd4a54d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# realsenseai/librealsense

> **SDK des caméras de profondeur RealSense, pour la robotique, le scan 3D et la vision.**

## Le problème
Exploiter une caméra stéréo exige de gérer flux, calibration et pilotes par plateforme.
Sans SDK, la profondeur est inutilisable.

## Ce que ça fait vraiment
Diffuse couleur et profondeur et fournit la calibration intrinsèque et extrinsèque.
API C et C++, avec enveloppes Python, ROS 2, C#, Unity et REST.
Outils de visualisation et de mesure de qualité ; accélération CUDA ou ROCm en option.

## Comment c'est branché
```mermaid
flowchart TD
  LX["src/linux"] --> CORE["src/core"]
  DS["src/ds"] --> CORE
  CORE --> PROC["src/proc"]
  CORE --> API["include/librealsense2"]
  API --> WR["wrappers"]
  API --> TL["tools/realsense-viewer"]
  UT["unit-tests"] --> API
```

## Essayer
```bash
pip install pyrealsense2
git clone https://github.com/realsenseai/librealsense.git
cd librealsense
mkdir build && cd build
cmake ..
cmake --build .
```

## Coût et pièges
Il faut une caméra RealSense, achat matériel.
La branche master reçoit aussi les bêtas, et les utilisateurs APT doivent mettre à jour la clé après le changement d'organisation.

## Ce que ce n'est pas
Pas compatible avec d'autres caméras selon le README.
Certaines bibliothèques récentes (Perception Studio) sont fermées.

## Alternatives
Aucune citée dans le README.

## Pour toi
À prendre si tu as cette caméra pour un projet de vision 3D : l'API Python donne la profondeur en quelques lignes ; sinon sans objet.

