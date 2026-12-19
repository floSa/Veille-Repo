---
schema: 1
depot: jaisurya-dev-art/rigby2d
source_readme_sha: 998700c2327ffc3f
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jaisurya-dev-art/rigby2d

> Éditeur libre d'animation squelettique 2D pour jeux et films, avec runtimes pour neuf moteurs.

## Le problème
Spine et Live2D sont payants et fermés pour animer des personnages 2D par os et maillages.

## Ce que ça fait vraiment
Éditeur de rig (os, maillages, IK) avec AutoRig depuis PSD, SVG ou Aseprite, timeline, atelier de film, rendu GPU. Exporte en JSON ou `.skel` joué par des runtimes (Godot, Unity, Phaser, PixiJS, Rust, etc.). Serveur MCP optionnel pour piloter via un assistant.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    A["PSD SVG Aseprite"] --> R["AutoRig"]
    R --> E["src/editor"]
    E --> C["src/core"]
    C --> X["JSON ou skel et atlas"]
    X --> T["runtimes/"]
    M["src/mcp"] --> C
```

## Essayer
```bash
git clone https://github.com/jaisurya-dev-art/rigby2d.git
cd rigby2d
npm install
npm run dev
```

## Coût et pièges
Gratuit, hors ligne. Marques et personnages du dossier branding propriétaires. Le README mentionne MIT et Apache 2.0 : le catalogue indique Apache-2.0. Démos DragonBones en CC BY-NC-SA.

## Ce que ce n'est pas
Pas un générateur d'art IA. Compatibilité Spine fournie sans garantie.

## Alternatives
Spine, DragonBones et Live2D sont cités comme équivalents.

## Pour toi
À ignorer : animation de jeu, hors périmètre data/IA, sauf si tu as un besoin 2D précis.

