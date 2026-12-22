---
schema: 1
depot: IntelRealSense/realsense-ros
source_readme_sha: 394fcda0a43d2168
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# IntelRealSense/realsense-ros

> Pilote ROS 2 des caméras de profondeur RealSense, pour la robotique et la vision.

## Le problème
Exploiter une caméra RealSense dans un système ROS demande de publier flux, calibrations et transformations.

## Ce que ça fait vraiment
Publie couleur, profondeur, infrarouge et IMU sur des topics, avec services et paramètres ajustables à chaud.
Applique filtres, alignement de profondeur et nuage de points.
Gère plusieurs caméras, la relecture de rosbag et un mode nœud à cycle de vie.

## Comment c'est branché
```mermaid
flowchart TD
  SRC["base_realsense_node.cpp"] --> MSG["realsense2_camera_msgs"]
  CMK["CMakeLists.txt"] --> SRC
  URDF["realsense2_description"] --> LAUN["view_model.launch.py"]
  RGBD["realsense2_rgbd_plugin"] --> MSG
  TST["test"] --> SRC
```

## Essayer
```bash
git clone https://github.com/realsenseai/realsense-ros.git -b ros2-master
colcon build
ros2 launch realsense2_camera rs_launch.py
```

## Coût et pièges
Il faut une caméra RealSense, ROS 2 et le SDK librealsense2.
Le dépôt a migré vers l'organisation realsenseai ; la redirection n'est pas garantie.

## Ce que ce n'est pas
ROS 1 n'est plus pris en charge, et Windows n'est pas supporté officiellement.
Activer le cycle de vie désactive les topics d'images compressées.

## Alternatives
Aucune alternative externe nommée ; la branche `ros1-legacy` reste pour ROS 1.

## Pour toi
Pertinent si tu fais de la vision 3D ou de la robotique avec ce matériel, sinon sans objet.

