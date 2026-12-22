---
schema: 1
depot: microsoft/microsoft-ui-xaml
source_readme_sha: c5c67557a014455b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [télémétrie]
verdict: ignorer
---

# microsoft/microsoft-ui-xaml

> **Couche d'interface WinUI de Microsoft : contrôles et styles pour les applications Windows en C# ou C++.**

## Le problème
Construire une application Windows au style Fluent demande des contrôles, des styles et une gestion des interactions cohérents. Les écrire soi-même coûte cher.

## Ce que ça fait vraiment
WinUI 3 fournit les contrôles d'interface, livrés avec le Windows App SDK, pour x86, x64 et ARM. Le dépôt contient le code de nombreux contrôles (sélecteur de couleur, graphiques, barre d'encre, vues défilantes, fil d'Ariane) et un compilateur XAML. WinUI 2 sert les applications UWP. Windows 10 1809 au minimum.

## Comment c'est branché
```mermaid
flowchart TD
  app["Application Windows"] --> winui["Couche WinUI"]
  winui --> color["ColorPicker.cpp"]
  winui --> items["ItemsView.cpp"]
  winui --> ink["InkToolbar.h"]
  btn["ButtonManager.cpp"] --> ink
  winui --> compiler["Compilateur XAML"]
  winui --> bread["BreadcrumbBar.cpp"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie vers Microsoft Learn et l'application WinUI 3 Gallery.

## Coût et pièges
Gratuit, mais Windows obligatoire et développement en C# ou C++. Le projet envoie des données d'usage à Microsoft, sauf pour les compilations privées. Plus de 2 500 issues ouvertes.

## Ce que ce n'est pas
Pas un framework multiplateforme : Windows seulement. Le câblage entre contrôles n'est pas établi par les sources fournies.

## Alternatives
Aucune alternative nommée dans le README, hors WinUI 2 pour UWP.

## Pour toi
À ignorer sauf si tu dois livrer une interface Windows native : ton travail data et MLOps ne passe pas par là.

