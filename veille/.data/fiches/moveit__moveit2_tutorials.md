---
schema: 1
depot: moveit/moveit2_tutorials
source_readme_sha: ff8e980f77773f2d
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# moveit/moveit2_tutorials

> **Documentation officielle de MoveIt 2 avec exemples exécutables pour robotique ROS 2.**

## Le problème
La planification de mouvement d'un bras robotique est difficile à apprendre sans exemples à jour et vérifiables.

## Ce que ça fait vraiment
Regroupe tutoriels, guides et concepts en reStructuredText, avec du code C++ et Python compilable injecté dans les pages. Un script construit le site HTML localement. Certains tutoriels restent à porter depuis MoveIt 1.

## Comment c'est branché
```mermaid
flowchart TD
  BL["build_locally.sh"] --> CF["conf.py"]
  CF --> TF["_scripts/tutorialformatter.py"]
  TF --> TU["doc/tutorials"]
  EX["doc/examples"] --> MG["move_group_interface/src"]
  CM["CMakeLists.txt"] --> MG
  CM --> MTC["mtc_node.cpp"]
```

## Essayer
```bash
git clone https://github.com/moveit/moveit2_tutorials.git
vcs import < moveit2_tutorials/moveit2_tutorials.repos
rosdep install -r --from-paths . --ignore-src --rosdistro rolling -y
colcon build --event-handlers desktop_notification- status- --cmake-args -DCMAKE_BUILD_TYPE=Release
```

## Coût et pièges
Demande ROS 2, un workspace colcon et MoveIt compilé depuis les sources (Ubuntu 24.04 pour rolling). La compilation est lourde. Versions distinctes rolling et Humble.

## Ce que ce n'est pas
Ce n'est pas la bibliothèque MoveIt, seulement sa documentation. Des pages peuvent encore porter la marque MoveIt 1.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller seulement si tu vas vers la robotique ; sinon hors périmètre data et MLOps.

