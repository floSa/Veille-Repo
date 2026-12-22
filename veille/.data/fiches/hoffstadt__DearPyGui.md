---
schema: 1
depot: hoffstadt/DearPyGui
source_readme_sha: 5ce0e53a0e2dcf28
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# hoffstadt/DearPyGui

> **Framework d'interface graphique** pour Python, rendu par le GPU, pour outils de bureau.

## Le problème
Faire une interface de bureau réactive en Python, avec des graphes denses, est pénible.

## Ce que ça fait vraiment
Il expose Dear ImGui, ImPlot et imnodes depuis Python.
Widgets, graphiques et éditeur de nœuds sont dessinés en mode immédiat.
Le README annonce plus d'un million de points affichés à 60 images par seconde.

## Comment c'est branché
```mermaid
flowchart TD
  DM["demo.py"] --> DP["dearpygui.py"]
  DP --> DC["dearpygui.cpp"]
  DC --> CTX["mvContext.cpp"]
  CTX --> REG["mvItemRegistry.cpp"]
  REG --> PL["mvPlotting.cpp"]
  CTX --> VL["mvViewport_linux.cpp"]
```

## Essayer
```bash
pip install dearpygui
python -m dearpygui.demo
```

## Coût et pièges
Gratuit, MIT. Python 3.8 64 bits minimum et un affichage graphique avec DirectX, Metal ou OpenGL.

## Ce que ce n'est pas
Pas un framework web ni un tableau de bord partageable par URL.
Rendu peu natif par rapport au système.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : bon choix pour un outil local d'inspection de signaux ou de métriques en temps réel.

