---
schema: 1
depot: Prayag2/drawy
source_readme_sha: 19dbddb183f65116
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [archivé, licence copyleft, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# Prayag2/drawy

> **Tableau blanc de dessin** en Qt et C++, désormais développé chez KDE.

## Le problème
Dessiner un schéma à main levée demande un outil léger sur le bureau.

## Ce que ça fait vraiment
D'après le code, les outils créent des formes, les actions passent par un historique avec annuler et rétablir.
Le canevas fait le rendu et un sérialiseur enregistre les dessins.
Le README se limite à annoncer le déménagement vers KDE Invent.

## Comment c'est branché
```mermaid
flowchart TD
  win["window.cpp"] --> tb["toolbar.cpp"]
  tb --> tool["tool.cpp"]
  tool --> fac["itemfactory.cpp"]
  tool --> ctrl["controller.cpp"]
  ctrl --> cmd["commandhistory.cpp"]
  cmd --> cv["canvas.cpp"]
  ctrl --> ser["serializer.cpp"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, GPL-3.0. Ce dépôt GitHub est archivé : suivre `invent.kde.org/graphics/drawy`.

## Ce que ce n'est pas
Ce n'est plus le dépôt actif.
Ce n'est pas un service collaboratif documenté.

## Alternatives
Le dépôt KDE Invent, indiqué par le README, est la suite officielle.

## Pour toi
À ignorer ici, car le code vivant est ailleurs et ce miroir n'apporte plus rien.

