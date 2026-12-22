---
schema: 1
depot: HarbourMasters/Lighthouse
source_readme_sha: 4b770b58a60edef6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# HarbourMasters/Lighthouse

> **Portage PC de Banjo-Kazooie avec multijoueur et randomizer, pour joueurs possédant la ROM.**

## Le problème
Jouer à Banjo-Kazooie sur PC impose sinon un émulateur, sans langues ajoutées ni mods intégrés.
Le jeu N64 d'origine n'a ni multijoueur en ligne ni randomizer.

## Ce que ça fait vraiment
Le code décompilé du jeu tourne sur une couche `src/port` qui remplace le matériel N64, compilée avec CMake.
Les ressources sont extraites de la ROM fournie par l'utilisateur dans une archive `bk.o2r`.
Il charge des romhacks, des packs de langues et des assets personnalisés, avec rendu DirectX 11, OpenGL ou Metal.

## Comment c'est branché
```mermaid
flowchart TD
  C2["src/core2 - logique de jeu"] --> C1["src/core1 - audio et base"]
  LEVELS["src/CCW et src/RBB - niveaux"] --> C2
  ULTRA["lib/ultralib - SDK N64"] --> C1
  PORT["src/port - Engine.cpp"] --> C2
  ASSETS["port/ - modèles et polices"] --> PORT
  CMAKE["CMakeLists.txt"] --> PORT
```

## Essayer
Aucune commande d'installation dans le README : télécharger une release, lancer l'exécutable et choisir sa ROM. Lancement direct d'un romhack :
```bash
./Lighthouse.exe -hack jiggies-of-time
```

## Coût et pièges
Gratuit, mais une copie prise en charge du jeu au format `.z64` est obligatoire ; vérifier son SHA-1.
La plupart des romhacks pris en charge n'ont pas été testés à fond.

## Ce que ce n'est pas
Pas un jeu fourni clé en main : aucun contenu protégé n'est distribué.
Pas un émulateur généraliste N64.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la data et l'IA : c'est un portage de jeu, utile seulement comme curiosité de décompilation C.

