---
schema: 1
depot: UZ-SLAMLab/ORB_SLAM3
source_readme_sha: b6dc671f967dd52e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: surveiller
---

# UZ-SLAMLab/ORB_SLAM3

> **Bibliothèque de SLAM visuel et inertiel en temps réel, pour chercheurs en robotique et vision.**

## Le problème
Localiser une caméra tout en cartographiant un lieu inconnu demande d'assembler suivi, optimisation et fermeture de boucle.
Le recalage après perte de suivi est un piège classique.

## Ce que ça fait vraiment
Calcule la trajectoire à partir de caméras monoculaires, stéréo ou RGB-D, pinhole ou fisheye, avec ou sans IMU.
Gère plusieurs cartes et les fusionne.
Fournit des exemples sur les jeux EuRoC et TUM-VI, des démos RealSense et des nœuds ROS.

## Comment c'est branché
```mermaid
flowchart TD
  SYS["System.cc"] --> TRK["Tracking.cc"]
  TRK --> FEA["ORBextractor.cc"]
  TRK --> LM["LocalMapping.cc"]
  LM --> OPT["Optimizer.cc"]
  OPT --> G2O["g2o"]
  LC["LoopClosing.cc"] --> DB["KeyFrameDatabase.cc"]
  LC --> ATL["Atlas.cc"]
```

## Essayer
```bash
git clone https://github.com/UZ-SLAMLab/ORB_SLAM3.git ORB_SLAM3
cd ORB_SLAM3
chmod +x build.sh
./build.sh
```

## Coût et pièges
C++11, Pangolin, OpenCV et Eigen3 à installer ; testé sur Ubuntu 16.04 et 18.04, ROS Melodic.
Une machine rapide (type i7) est recommandée pour le temps réel ; la caméra doit être calibrée.

## Ce que ce n'est pas
Pas un produit prêt à l'emploi ni un système de navigation.
L'environnement testé est daté et la licence GPL-3.0 contraint l'intégration commerciale.

## Alternatives
- raulmur/ORB_SLAM2 : le prédécesseur, sans volet inertiel ni multi-cartes.

## Pour toi
Référence académique à connaître si tu fais de la vision embarquée, mais prévois du temps de portage : le dépôt n'évolue plus depuis 2024.

