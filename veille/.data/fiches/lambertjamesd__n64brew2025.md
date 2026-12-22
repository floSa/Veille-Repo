---
schema: 1
depot: lambertjamesd/n64brew2025
source_readme_sha: b9809b0cd8fd7e01
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# lambertjamesd/n64brew2025

> Jeu Nintendo 64 en C réalisé pour une game jam, avec chaîne d'export depuis Blender.

## Le problème
Créer un jeu N64 demande de convertir modèles, niveaux et sons aux formats de la console.

## Ce que ça fait vraiment
Le Makefile exporte les niveaux Blender via des scripts Python, puis compile le moteur avec libdragon et tiny3d.
`main.c` lance la scène, qui orchestre rendu, collisions, joueur et cinématiques.
Les options audio se règlent par des fichiers texte à côté des sons.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> ME["tools/mesh_export/scene.py"]
  MK --> MAIN["src/main.c"]
  MAIN --> SCN["src/scene/scene.c"]
  SCN --> REN["render_scene.c"]
  SCN --> COL["collision_scene.c"]
  SCN --> PL["src/player/player.c"]
```

## Essayer
```bash
docker build . -t n64brew2025
docker run -v ./:/n64brew2025 -it --rm n64brew2025 make
```

## Coût et pièges
Sans Docker, il faut libdragon (branche preview), tiny3d et Blender 4.5.8 avec la variable `BLENDER_4`.

## Ce que ce n'est pas
Ce n'est pas un moteur réutilisable documenté : c'est une participation à une jam.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : jeu rétro pour console, sans apport pour la data ou l'IA.

