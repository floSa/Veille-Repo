---
schema: 1
depot: microsoft/AirSim
source_readme_sha: 739ec3eb8b23d5a6
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# microsoft/AirSim

> **Simulateur de drones et de voitures** sur Unreal Engine, pour la recherche en IA autonome.

## Le problème
Tester vision et apprentissage par renforcement sur de vrais véhicules coûte cher et casse du matériel.

## Ce que ça fait vraiment
Plugin Unreal (Unity en expérimental) au cœur C++ AirLib, pilotable par API RPC en Python, C++, C# et Java. Simulation logicielle ou matérielle avec PX4 et ArduPilot, collecte d'images, profondeur, segmentation et météo.

## Comment c'est branché
```mermaid
flowchart TD
  PY["PythonClient"] --> AL["AirLib"]
  RL["reinforcement_learning"] --> PY
  RO["ros2/src"] --> AL
  UE["Unreal/Plugins"] --> AL
  AL --> MV["MavLinkCom"]
  AL --> SG["SGM stéréo"]
```

## Essayer
Aucune commande documentée dans le README : télécharger les binaires (Windows, Linux) ou compiler via la documentation.

## Coût et pièges
Gratuit ; il faut Unreal et, en pratique, un GPU. Le README annonce « Project AirSim » comme nouveauté, signe que l'effort s'est déplacé.

## Ce que ce n'est pas
Pas une bibliothèque Python autonome : le simulateur est lourd à installer et à compiler.

## Alternatives
Non documenté.

## Pour toi
À surveiller pour générer des données synthétiques de vision, mais vérifier l'état de maintenance avant d'investir.

