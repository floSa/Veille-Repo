---
schema: 1
depot: roflmuffin/CounterStrikeSharp
source_readme_sha: e760c13fd220202a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# roflmuffin/CounterStrikeSharp

> **Framework C# de modding** serveur pour écrire des plugins Counter-Strike 2.

## Le problème
Écrire des plugins serveur pour CS2 au niveau natif donne un code difficile à tester et à maintenir.

## Ce que ça fait vraiment
Un plugin Metamod en C++ charge un runtime .NET 8 et expose les fonctions du moteur à C#.
Commandes console et chat, événements de jeu, minuteries, écouteurs.
Accès aux valeurs des joueurs via le système de schéma.

## Comment c'est branché
```mermaid
flowchart TD
  MM["src/mm_plugin.cpp"] --> CORE["src/core/"]
  CORE --> SCR["src/scripting/ natives"]
  SCR --> LIBS["libraries/dotnet/ hostfxr"]
  LIBS --> API["CounterStrikeSharp.API"]
  API --> EX["examples/"]
```

## Essayer
```bash
git clone https://github.com/roflmuffin/counterstrikesharp
git submodule update --init --recursive
mkdir build
cd build
cmake ..
cmake --build . --config Debug
```

## Coût et pièges
Il faut un serveur CS2 avec Metamod Source, et CMake pour compiler.
Licence GPLv3 avec une exemption pour les plugins publiés, à lire dans LICENSE.

## Ce que ce n'est pas
Ce n'est pas un triche côté client.
Certaines fonctions, comme les variables de console factices, ne sont pas entièrement rétro-conçues.

## Alternatives
Aucune citée comme remplaçante ; le README crédite SourceMod et Source.Python comme inspirations.

## Pour toi
À ignorer, car c'est du modding de serveur de jeu sans rapport avec la data ou le MLOps.

