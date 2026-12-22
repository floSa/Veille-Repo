---
schema: 1
depot: Pathoschild/SMAPI
source_readme_sha: c7f840b6dd002482
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Pathoschild/SMAPI

> **Chargeur de mods** et API pour le jeu Stardew Valley, destiné aux joueurs et moddeurs.

## Le problème
Sans chargeur, les mods de code ne peuvent pas exister, et un mod cassé peut faire planter le jeu.

## Ce que ça fait vraiment
Charge les mods au démarrage et leur expose des API et des événements, sans modifier les fichiers du jeu.
Réécrit le code compilé des mods pour la compatibilité entre Windows, macOS et Linux.
Intercepte les erreurs, désactive les mods obsolètes et vérifie les mises à jour.
Sauvegarde les parties chaque jour et en garde dix.

## Comment c'est branché
```mermaid
flowchart TD
  SLN["SMAPI.slnx"] --> SM["src/SMAPI"]
  SLN --> SW["src/SMAPI.Web"]
  SM --> TK["src/SMAPI.Toolkit"]
  SM --> CC["src/SMAPI.Mods.ConsoleCommands"]
  SW --> TK
  SW --> BG["BackgroundService.cs"]
```

## Essayer
Aucune commande documentée. Suivre le guide joueur lié dans le README.

## Coût et pièges
Gratuit, mais le jeu Stardew Valley est nécessaire.

## Ce que ce n'est pas
Ce n'est pas un mod de contenu ni un cadre de modding générique.
La licence LGPL-3.0 impose de partager les modifications de la bibliothèque.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est du modding de jeu, sans application data ou IA.

