---
schema: 1
depot: zimbadev/crystalserver
source_readme_sha: e2894a0700be52b8
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# zimbadev/crystalserver

> **Émulateur de serveur MMORPG** en C++ de type Tibia, pour héberger son propre serveur de jeu.

## Le problème
Héberger un serveur Tibia demande une distribution stable et son contenu.

## Ce que ça fait vraiment
Fork de The Forgotten Server : le moteur gère créatures, objets et boucle de jeu.
Une API Lua charge le contenu des dossiers `data`, `data-global` et `data-crystal`.
La persistance passe par un schéma SQL ; des scripts guidés automatisent la compilation.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> ENT["src/crystalserver.cpp"]
  ENT --> GAME["src/game"]
  GAME --> CRE["src/creatures"]
  GAME --> LUA["src/lua"]
  LUA --> DATA["data core.lua"]
  GAME --> IO["src/io"]
  IO --> SQL["schema.sql"]
```

## Essayer
```bash
chmod +x linux_installer.sh
./linux_installer.sh
```

## Coût et pièges
Gratuit, GPL-2.0. Compilation C++ et base de données requises ; ne pas lancer le script avec `sudo`. Un client de jeu séparé est nécessaire.

## Ce que ce n'est pas
Ce n'est pas le jeu officiel ni un client.
L'éditeur de cartes est un outil séparé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : serveur de jeu, hors de tout besoin data ou MLOps.

