---
schema: 1
depot: carla-simulator/carla
source_readme_sha: 8c3cd3cbc5067130
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [GPU, beaucoup de RAM, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# carla-simulator/carla

> **Simulateur open source** de conduite autonome sur Unreal Engine, pour la recherche.

## Le problème
Entraîner et valider une conduite autonome sur route réelle est coûteux et dangereux.

## Ce que ça fait vraiment
Simule villes et véhicules, avec capteurs et conditions configurables.
Des clients Python ou C++ pilotent la simulation via LibCarla.
Les ressources 3D sont ouvertes ; un pont ROS 2 natif s'active à la compilation.

## Comment c'est branché
```mermaid
flowchart TD
  SET["CarlaSetup.sh"] --> CM["CMakeLists.txt"]
  CM --> LIB["LibCarla"]
  CM --> UE["CarlaUnreal"]
  LIB --> UE
  LIB --> PY["PythonAPI"]
  ROS["Ros2Native"] --> LIB
```

## Essayer
```bash
git clone -b ue58-dev https://github.com/carla-simulator/carla.git CarlaUE5
cd CarlaUE5
./CarlaSetup.sh --interactive
```

## Coût et pièges
RTX 3070 ou mieux, 16 Go de VRAM, plus de 32 Go de RAM. Compte GitHub lié à Epic Games pour le moteur ; compilation longue et gourmande en disque.

## Ce que ce n'est pas
La branche `ue58-dev` diffère nettement de la version Unreal Engine 4.26.
Pas un logiciel embarqué pour un vrai véhicule.

## Alternatives
La branche `ue4-dev` : version Unreal Engine 4.26.

## Pour toi
À surveiller : très pertinent pour de la vision ou du renforcement appliqués à la conduite, mais le matériel exigé est lourd.

