---
schema: 1
depot: andrewmd5/Borderless-Gaming
source_readme_sha: ec3c485348c3fe7c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# andrewmd5/Borderless-Gaming

> **Utilitaire Windows** qui affiche les jeux fenêtrés en plein écran sans bordure.

## Le problème
Le plein écran exclusif rend le passage à une autre fenêtre lent ou instable.

## Ce que ça fait vraiment
Repère les processus de jeux et modifie leurs fenêtres pour occuper l'écran.
Gère des favoris et un démarrage automatique.
Interface WinForms traduite, dont en français.

## Comment c'est branché
```mermaid
flowchart TD
  PROG["Program.cs"] --> FORMS["Forms"]
  FORMS --> PW["ProcessWatcher.cs"]
  PW --> MAN["Manipulation.cs"]
  PW --> CFG["Config.cs"]
  PROG --> SYS["AutoStart.cs"]
```

## Essayer
Aucune commande documentée : achat sur Steam, ou clonage puis compilation « Release » dans Visual Studio 2017.

## Coût et pièges
Payant sur Steam ; la compilation depuis les sources (GPL-2.0) est gratuite mais demande Windows et Visual Studio.

## Ce que ce n'est pas
Ce n'est pas un optimiseur de performances.
Le dernier push date de septembre 2025.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : confort de jeu, sans rapport avec la data, l'IA ou le MLOps.

