---
schema: 1
depot: godotengine/godot-cpp
source_readme_sha: be3baedc5a896c42
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# godotengine/godot-cpp

> **Liaisons C++** officielles de l'API GDExtension, pour étendre le moteur de jeu Godot.

## Le problème
Écrire du code natif pour Godot à partir de l'interface C brute est long et source d'erreurs.

## Ce que ça fait vraiment
Génère les classes C++ à partir de la description JSON de l'API Godot.
Compile avec SCons ou CMake une bibliothèque à lier à son extension.
Permet de cibler une version d'API, à partir de Godot 4.3 pour la version 10.

## Comment c'est branché
```mermaid
flowchart TD
  API["extension_api json"] --> BG["binding_generator.py"]
  BG --> INC["include/godot_cpp"]
  SC["SConstruct ou CMakeLists.txt"] --> BG
  INC --> SRC["src/godot.cpp"]
  SRC --> TST["test/ extension exemple"]
```

## Essayer
```bash
scons api_version=4.3
godot --dump-extension-api
scons custom_api_file=extension_api.json
```

## Coût et pièges
Les mêmes prérequis C++ que la compilation de Godot. Une extension visant 4.4 ne tourne pas sur 4.3.

## Ce que ce n'est pas
Ce n'est pas le moteur lui-même.
Pour Godot 3.x, il faut la branche `3.x` ou `3.6`.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf environnement de simulation sous Godot, car c'est du développement de jeu en C++.

