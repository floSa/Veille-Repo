---
schema: 1
depot: keymapperorg/KeyMapper
source_readme_sha: 5240cf348140d2d9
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

# keymapperorg/KeyMapper

> **Application Android** qui réaffecte touches et boutons à des macros, pour utilisateurs avancés.

## Le problème
Android ne permet pas de changer librement le rôle des boutons d'un téléphone, d'un clavier ou d'une manette.

## Ce que ça fait vraiment
Associe des déclencheurs (appui long, double appui, combinaisons) à plus de 100 actions.
Contraintes par application, écran verrouillé ou média en cours.
Boutons virtuels à l'écran réaffectables comme des touches réelles.
D'après le code, un pont privilégié intercepte les entrées et les associations sont stockées avec Room.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> BASE["base/src"]
  BASE --> SYSM["system/src"]
  BASE --> EVD["evdev/src"]
  BASE --> DAT["data/src : Room"]
  SYSM --> SYB["sysbridge/src"]
  API["api/src"] --> BASE
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation en ligne.

## Coût et pièges
Aucun coût annoncé. La prise en charge dépend de l'appareil.
Les gâchettes et joysticks de manette ne sont pas gérés.

## Ce que ce n'est pas
Ce n'est pas un outil d'automatisation de bureau : Android uniquement.
La licence GPL-3.0 impose de redistribuer les dérivés sous la même licence.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un confort d'usage mobile, sans apport pour un travail data ou MLOps.

