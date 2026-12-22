---
schema: 1
depot: Livox-SDK/livox_ros_driver2
source_readme_sha: 51f30ec2fdf67111
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# Livox-SDK/livox_ros_driver2

> **Pilote ROS et ROS2** pour connecter les LiDAR Livox, à destination des roboticiens.

## Le problème
Sans pilote, les données d'un LiDAR Livox ne sont pas disponibles dans ROS.

## Ce que ça fait vraiment
Lit les paquets du capteur et publie des nuages de points en PointCloud2 ou en format Livox. Des fichiers de lancement et JSON règlent modèle, ports, fréquence et paramètres extrinsèques, y compris pour plusieurs capteurs.

## Comment c'est branché
```mermaid
flowchart TD
  LR["launch_ROS1 et ROS2"] --> DN["driver_node.cpp"]
  CJ["config/MID360_config.json"] --> PC["parse_cfg_file"]
  DN --> PC
  DN --> LL["lds_lidar.cpp"]
  LL --> CB["livox_lidar_callback.cpp"]
  CB --> PH["pub_handler.cpp"]
  PH --> LD["lddc.cpp"]
```

## Essayer
```bash
git clone https://github.com/Livox-SDK/livox_ros_driver2.git ws_livox/src/livox_ros_driver2
source /opt/ros/humble/setup.sh
./build.sh humble
ros2 launch livox_ros_driver2 rviz_HAP_launch.py
```

## Coût et pièges
Il faut un capteur Livox, Ubuntu, ROS et Livox-SDK2 installé à part. Le dépôt doit être placé dans `src/`.

## Ce que ce n'est pas
Selon l'éditeur, un outil de débogage déconseillé en production. Il ne fait ni cartographie ni perception.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf projet robotique avec ce matériel, car il n'a pas d'usage sans le capteur.

