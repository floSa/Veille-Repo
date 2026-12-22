---
schema: 1
depot: xCollateral/VulkanMod
source_readme_sha: 0c97338392f9f0d7
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# xCollateral/VulkanMod

> Mod Fabric remplaçant le rendu OpenGL de Minecraft par un moteur Vulkan.

## Le problème
Le rendu OpenGL de Minecraft pèse sur le CPU et le GPU.

## Ce que ça fait vraiment
Remplace le moteur de rendu par un moteur Vulkan.
Optimise le terrain, la construction des chunks et les entités.
Ajoute le support Wayland natif et le plein écran fenêtré.

## Comment c'est branché
```mermaid
flowchart TD
  G4["gradlew"] --> G3["settings.gradle"]
  G3 --> G1["build.gradle"]
  G2["gradle.properties"] --> G1
  G1 --> S1["src/main"]
  A["assets/vulkanmod"] --> S1
```

## Essayer
Aucune commande documentée : installer Fabric puis déposer `VulkanMod.jar` dans `.minecraft/mods`.

## Coût et pièges
Gratuit. GPU compatible Vulkan nécessaire (implicite) ; les shaders passent par Beryl.

## Ce que ce n'est pas
Pas un pack de shaders. Aucun gain chiffré n'est donné.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : optimisation graphique de jeu, sans lien avec l'IA ou les données.

