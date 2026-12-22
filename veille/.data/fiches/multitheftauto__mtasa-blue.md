---
schema: 1
depot: multitheftauto/mtasa-blue
source_readme_sha: 497817f7d550b92d
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# multitheftauto/mtasa-blue

> **Modification** ajoutant le jeu en réseau à GTA San Andreas, pour joueurs et créateurs de serveurs.

## Le problème
GTA San Andreas est un jeu solo sans mode réseau ni serveurs scriptables.

## Ce que ça fait vraiment
Injecte du code dans le jeu sans modifier ses fichiers, ajoute réseau et interface. Un serveur séparé exécute des modes de jeu en Lua, regroupés en « ressources » téléchargées automatiquement par les clients, pour des centaines de joueurs.

## Comment c'est branché
```mermaid
flowchart TD
  CC["Client/core"] --> CG["Client/game_sa"]
  CC --> CM["Client/mods"]
  SL["Server/launcher"] --> SC["Server/core"]
  SC --> SM["Server/mods"]
  CM --> SS["Shared/sdk"]
  SM --> SS
  PM["premake5.lua"] --> CC
```

## Essayer
```bash
docker pull ghcr.io/multitheftauto/mtasa-blue-build:latest
docker run --rm -v `pwd`:/build ghcr.io/multitheftauto/mtasa-blue-build:latest --arch=x64
```

## Coût et pièges
Nécessite le jeu original. Sous Windows, compilation avec Visual Studio 2026 et DirectX SDK ; les builds ARM serveur sont expérimentaux.

## Ce que ce n'est pas
Pas un jeu autonome ni un produit de Rockstar. Sous Linux, seul le serveur se compile.

## Alternatives
non documenté

## Pour toi
À ignorer pour la data et l'IA : intéressant seulement comme étude de cas C++ d'injection et de moteur réseau.

