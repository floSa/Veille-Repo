---
schema: 1
depot: apache/nuttx
source_readme_sha: 36409089c8b267e3
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/nuttx

> Système temps réel de petite empreinte, conforme POSIX, pour microcontrôleurs de 8 à 64 bits.

## Le problème
Programmer un microcontrôleur avec des interfaces portables plutôt qu'avec un SDK propre à chaque puce.

## Ce que ça fait vraiment
RTOS qui suit les standards POSIX et ANSI, avec des API d'autres systèmes pour le reste.
Pilotes pour de nombreuses familles ARM, USB, audio, réseau.
Un simulateur permet d'essayer sans carte.

## Comment c'est branché
```mermaid
flowchart TD
  app(("Application")) --> aie["ai_engine.h"]
  aie --> drv["ai_engine.c"]
  app --> xapi["xbox-controller.h"]
  xbox["usbhost_xboxcontroller.c"] --> xapi
  app --> audio["audio.c"]
  am["AM335x drivers"] --> core["ARM core support"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide de démarrage.

## Coût et pièges
Gratuit, Apache-2.0. Toolchain croisée et carte à prévoir, hors simulateur.

## Ce que ce n'est pas
Pas un Linux embarqué.
Le README ne détaille ni les cartes supportées ni la mise en route.

## Alternatives
VxWorks est cité comme source d'API, sans dépôt.

## Pour toi
À ignorer : embarqué bas niveau, loin du MLOps sauf projet edge sur microcontrôleur.

