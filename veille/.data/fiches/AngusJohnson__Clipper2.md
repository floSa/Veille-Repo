---
schema: 1
depot: AngusJohnson/Clipper2
source_readme_sha: 95149b05ea0b8c32
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [archivé]
verdict: surveiller
---

# AngusJohnson/Clipper2

> **Bibliothèque** de découpage et décalage de polygones en C++, C# et Delphi, pour développeurs géométrie.

## Le problème
Calculer proprement intersections, unions et décalages de polygones complexes à la main est source d'erreurs.
Les cas dégénérés cassent les implémentations maison.

## Ce que ça fait vraiment
Elle réalise intersection, union, différence et XOR sur polygones simples ou complexes, ainsi que le décalage (offset).
Code disponible en C++17, C# et Delphi, exposable par DLL ; des portages tiers existent (Go, Rust, Java, TypeScript, WASM).
L'auteur se retire : le dépôt n'est plus mis à jour, la suite est confiée à Seth Hillibrand, en C++ seulement.

## Comment c'est branché
```mermaid
flowchart TD
  core["clipper.core.h"] --> eng["clipper.engine.cpp"]
  core --> off["clipper.offset.cpp"]
  core --> rect["clipper.rectclip.cpp"]
  eng --> tri["clipper.triangulation.cpp"]
  eng --> dll["DLL/CPP_DLL/dllmain.cpp"]
  eng --> cs["CSharp Clipper.Engine.cs"]
  eng --> dp["Delphi Clipper.Engine.pas"]
```

## Essayer
Aucune commande documentée ; le README renvoie à des exemples `SimpleClipping` et `Inflate` pour chaque langage.

## Coût et pièges
Gratuit, licence BSL-1.0. Compilation C++17, Delphi 7 ou plus, ou .NET pour le C#.
Ne pas ouvrir d'issues ici : le développement continue ailleurs.

## Ce que ce n'est pas
Pas un projet abandonné en bloc, mais ce dépôt-ci est figé. Les versions C# et Delphi ne seront pas reprises par le successeur.

## Alternatives
- PolyClipping/Clipper2 : le successeur maintenu (C++ seul).
- countertype/clipper2-ts : portage pour un usage TypeScript.
- larsbrubaker/clipper2-rust : portage pour un projet Rust.

## Pour toi
À suivre si tu traites de la géométrie 2D (annotations, zones, masques) : prends le successeur, ce dépôt ne recevra plus de correctifs.

