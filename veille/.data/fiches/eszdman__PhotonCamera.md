---
schema: 1
depot: eszdman/PhotonCamera
source_readme_sha: 507caaee72ab3e04
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# eszdman/PhotonCamera

> Appareil photo Android avec traitement d'image avancé, pour utilisateurs et curieux de photographie computationnelle.

## Le problème
L'appareil photo fourni par le constructeur laisse peu de contrôle sur le traitement et la réduction de bruit varie selon les modèles.

## Ce que ça fait vraiment
D'après le code, l'application pilote la capture et applique un traitement avancé, notamment réduction de bruit et alignement de rafales. Des outils de calibrage et une liste d'appareils pris en charge l'accompagnent. Le README ne décrit que les bibliothèques d'interface utilisées.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle"] --> APP["app/src"]
  SET --> CBAR["circularbarlib/src"]
  APP --> CBAR
  APP --> SUP["app/SupportedList.txt"]
  NOISE["tools/noise-blend-calibration"] --> APP
  ALIGN["tools/alignment-bench"] --> APP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit, licence GPL-3.0 : toute redistribution dérivée doit rester sous GPL. La compatibilité dépend de l'appareil.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de traitement d'image réutilisable. Le README ne documente ni les algorithmes ni la compilation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf curiosité pour l'alignement de rafales : la documentation est trop mince pour en tirer quelque chose sans lire tout le code.

