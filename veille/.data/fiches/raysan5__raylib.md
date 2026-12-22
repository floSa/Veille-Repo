---
schema: 1
depot: raysan5/raylib
source_readme_sha: cf122c1e570836ae
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# raysan5/raylib

> **Bibliothèque C** simple de programmation de jeux, pour prototypage, outils et enseignement.

## Le problème
Ouvrir une fenêtre, dessiner et jouer un son en C demande d'assembler plusieurs bibliothèques.

## Ce que ça fait vraiment
Fenêtre, entrées, dessin 2D et 3D, textures, polices, modèles animés et audio.
Sans dépendance externe, avec rendu OpenGL ou logiciel.
Liaisons vers de nombreux langages et plus de 220 exemples.

## Comment c'est branché
```mermaid
flowchart TD
  A["raylib.h"] --> C["rcore.c"]
  A --> M["rmodels.c"]
  A --> S["raudio.c"]
  C --> P["src/platforms"]
  C --> G["rlgl.h"]
  M --> G
  P --> SW["rlsw.h"]
```

## Essayer
Aucune commande d'installation dans le README : binaires dans les publications et instructions dans le wiki.

## Coût et pièges
Gratuit, licence zlib permissive. Un compilateur C est nécessaire. Pas de documentation d'API classique, seulement une fiche récapitulative et les exemples.

## Ce que ce n'est pas
Pas un moteur de jeu avec éditeur. Une seule fenêtre par défaut, pas de texte de droite à gauche ni d'émojis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : bibliothèque graphique de jeu, sauf besoin ponctuel d'une simulation visuelle.

