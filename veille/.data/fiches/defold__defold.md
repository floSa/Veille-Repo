---
schema: 1
depot: defold/defold
source_readme_sha: 7fb9b42df98bbf9e
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: ignorer
---

# defold/defold

> **Moteur de jeu** complet avec éditeur et outil de build en ligne de commande.

## Le problème
Créer un jeu multiplateforme sans moteur impose de gérer rendu, objets, empaquetage et cibles mobiles et web séparément.

## Ce que ça fait vraiment
Le dépôt contient le moteur C++ (`engine`), l'éditeur (`editor`, en Clojure) et Bob, l'outil qui compile les projets. Vise notamment iOS, Android et HTML5. Des scripts construisent le moteur à partir de bibliothèques externes, que l'éditeur et Bob embarquent.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["external"] --> ENG["engine/engine"]
  SCR["scripts/build.py"] --> ENG
  DLIB["engine/dlib"] --> GFX["engine/graphics"]
  GFX --> GOBJ["engine/gameobject"]
  GOBJ --> ENG
  EDI["editor/src"] --> BOB["com.dynamo.cr.bob"]
  BOB --> ENG
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux guides d'installation et de compilation.

## Coût et pièges
Gratuit. Compiler le moteur demande d'installer toute la chaîne d'outils. La licence n'est pas reconnue par GitHub : la lire avant tout usage commercial.

## Ce que ce n'est pas
Ce dépôt est la source du moteur, pas le point d'entrée pour faire un jeu : un développeur de jeu télécharge l'éditeur. La gouvernance est à vérifier, le README n'en dit rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors sujet pour la data et l'IA, sauf projet de jeu à côté.

