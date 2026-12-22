---
schema: 1
depot: ocornut/imgui
source_readme_sha: 04975301f7c075b1
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# ocornut/imgui

> **Interface graphique immédiate** en C++ pour outils de débogage et de visualisation intégrés.

## Le problème
Ajouter un panneau de réglage dans un moteur ou une application 3D avec une interface classique oblige à synchroniser des états en double.

## Ce que ça fait vraiment
Le code appelle des widgets à chaque image ; la bibliothèque produit des tampons de sommets que l'application affiche.
Elle n'a pas de dépendance externe et fournit des backends pour DirectX, Metal, OpenGL, Vulkan, WebGPU, GLFW et SDL.

## Comment c'est branché
```mermaid
flowchart TD
  app(("Application")) --> api["imgui.h"]
  api --> ctx["imgui.cpp"]
  ctx --> widgets["imgui_widgets.cpp"]
  ctx --> draw["imgui_draw.cpp"]
  platform["Platform backends"] --> ctx
  draw --> renderer["Renderer backends"]
  renderer --> gpu{{"Graphics API"}}
```

## Essayer
Aucune commande documentée : ajouter les fichiers `imgui*.cpp` et `imgui*.h` à son projet, puis appeler `ImGui::ShowDemoWindow()`.

## Coût et pièges
Gratuit sous MIT, avec appel au sponsoring. C++ et une boucle de rendu sont nécessaires.

## Ce que ce n'est pas
Pas destiné à l'interface d'un utilisateur final : ni accessibilité ni texte de droite à gauche. Les liaisons Python sont tierces.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Intéressant seulement pour un outil de visualisation temps réel en C++ ou via une liaison Python ; pas pour des tableaux de bord classiques.

