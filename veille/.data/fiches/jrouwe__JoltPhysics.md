---
schema: 1
depot: jrouwe/JoltPhysics
source_readme_sha: ad1bc97a1bd81f5f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# jrouwe/JoltPhysics

> **Moteur physique C++** multicœur pour corps rigides et collisions, destiné aux jeux et à la VR.

## Le problème
Les moteurs existants gênent l'accès concurrent aux données physiques et le chargement en arrière-plan.

## Ce que ça fait vraiment
Simule corps rigides, contraintes, ragdolls, véhicules, corps mous et cheveux sur GPU.
Les requêtes de collision tournent en parallèle des ajouts et de la simulation.
La simulation est déterministe, ce qui permet la réplication par les seules entrées.
Ne dépend que de la bibliothèque standard, sans RTTI ni exceptions.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["Jolt/Core"] --> PHY["Jolt/Physics"]
  MATH["Jolt/Math"] --> PHY
  GEO["Jolt/Geometry"] --> PHY
  PHY --> TF["TestFramework"]
  SA["Samples"] --> TF
  PHY --> JV["JoltViewer"]
```

## Essayer
Aucune commande documentée dans le README : voir l'exemple HelloWorld et la section Build.

## Coût et pièges
Gratuit. Visual Studio 2022+, Clang 16+ ou GCC 12+, C++17 ; SSE2 minimum sur x86.

## Ce que ce n'est pas
Pas un moteur de jeu ni un simulateur scientifique : l'auteur parle d'approximations pour jeux et VR.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf pour bâtir un environnement de simulation maison, car les liaisons Python citées sont tierces.

