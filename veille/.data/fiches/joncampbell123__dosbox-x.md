---
schema: 1
depot: joncampbell123/dosbox-x
source_readme_sha: a6bea8ce7cbf0c3e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# joncampbell123/dosbox-x

> Émulateur de PC DOS et Windows 9x, pour jeux, logiciels anciens et préservation.

## Le problème
Les logiciels DOS, Windows 3.x ou 9x et PC-98 ne tournent plus sur les machines actuelles.

## Ce que ça fait vraiment
Fork de DOSBox tourné vers la précision, il émule processeurs, périphériques et DOS. Il ajoute menus graphiques, sauvegardes d'état, FAT32, impression, réseau NE2000 et 3dfx. Une version sort chaque mois.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/dosbox.cpp"] --> C["src/cpu"]
  M --> H["src/hardware"]
  M --> D["src/dos"]
  D --> B["src/builtin"]
  A["Makefile.am"] --> M
  T["tests"] --> D
```

## Essayer
Aucune commande d'installation dans le README, qui renvoie à la page INSTALL. Seule option de ligne de commande citée : `-securemode`.

## Coût et pièges
Gratuit. L'émulateur n'est pas un bac à sable sûr : ne pas l'exécuter en administrateur ni sur un système sensible.

## Ce que ce n'est pas
Ce n'est pas un outil de confinement de logiciels suspects. Des réglages manuels sont parfois nécessaires.

## Alternatives
- DOSBox : suffit pour les jeux DOS courants.

## Pour toi
À ignorer : rétro-informatique, sauf besoin de relancer un logiciel métier très ancien.

