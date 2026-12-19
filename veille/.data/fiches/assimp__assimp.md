---
schema: 1
depot: assimp/assimp
source_readme_sha: d66ee5abbcedc7da
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# assimp/assimp

> Bibliothèque C++ qui charge plus de 40 formats 3D dans une structure mémoire commune.

## Le problème
Chaque format 3D (OBJ, FBX, glTF…) a son propre lecteur. Sans couche commune, on réécrit l'import pour chacun.

## Ce que ça fait vraiment
Importe plus de 40 formats vers une scène en mémoire, puis applique des étapes de post-traitement (triangulation, normales, optimisation). Exporte vers un nombre croissant de formats. Fournit une API C, un outil en ligne de commande, et des ports (Python, .NET, Rust, JVM, etc.).

## Comment c'est branché
```mermaid
flowchart TD
  A["Application"] --> B["API C++ / CApi"]
  B --> C["Common (ImporterRegistry, IOSystem)"]
  C --> D["AssetLib (OBJ, FBX, glTF)"]
  D --> E["Scène en mémoire"]
  E --> F["PostProcessing"]
  F --> G["Exporters"]
```

## Essayer
```bash
git clone https://github.com/assimp/assimp
cd assimp
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug -DASSIMP_BUILD_TESTS=ON -DASSIMP_INSTALL=OFF -S . -B build
cmake --build build --target unit
ctest --test-dir build -C Debug -j12
```

## Coût et pièges
Gratuit. Il faut CMake, Ninja et un compilateur C++. La licence est présente mais non identifiée par GitHub : à lire dans le fichier LICENSE avant tout usage commercial. Plus de 600 issues ouvertes.

## Ce que ce n'est pas
Pas un moteur de rendu ni un éditeur 3D : seulement import, export et post-traitement. Les ports vers d'autres langages sont des projets annexes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile seulement si ton pipeline IA ingère des données 3D (vision, simulation), sinon hors sujet.

