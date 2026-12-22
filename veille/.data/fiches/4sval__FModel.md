---
schema: 1
depot: 4sval/FModel
source_readme_sha: c67674382511a07e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# 4sval/FModel

> **Explorateur d'archives de jeux Unreal Engine en C#, pour moddeurs et curieux.**

## Le problème
Les archives UE4 et UE5 sont illisibles sans un outil capable de les analyser.

## Ce que ça fait vraiment
Application de bureau WPF organisée en MVVM.
Elle s'appuie sur la bibliothèque CUE4Parse pour lire les archives.
Elle permet de parcourir, prévisualiser et convertir les ressources, avec une vue 3D en OpenGL.
Des réglages locaux et des API externes complètent l'interface.

## Comment c'est branché
```mermaid
flowchart TD
  Views["Views (XAML)"] --> VM["ViewModels"]
  VM --> CUE["CUE4Parse"]
  VM --> CP["Creator Package"]
  VM --> IMG["ImGuiController.cs"]
  IMG --> SH["OpenGL Shaders"]
  VM --> SET["UserSettings.cs"]
  VM --> API["DynamicApiEndpoint.cs"]
```

## Essayer
Aucune commande documentée. Le README renvoie à des instructions d'installation externes.

## Coût et pièges
Gratuit ; application de bureau .NET (WPF), donc pensée pour Windows. Aucune clé ni compte signalé par le README.
L'extraction de ressources d'un jeu peut enfreindre ses conditions d'utilisation.

## Ce que ce n'est pas
Pas un moteur de jeu ni un éditeur de mods complet. Il ne couvre que les jeux Unreal Engine.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Sans intérêt pour un profil data ou MLOps, car il ne sert qu'à explorer les ressources de jeux.

