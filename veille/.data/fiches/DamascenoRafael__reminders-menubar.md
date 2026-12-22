---
schema: 1
depot: DamascenoRafael/reminders-menubar
source_readme_sha: 3a2645ba5f625ca2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# DamascenoRafael/reminders-menubar

> Application de barre de menus macOS pour gérer les rappels Apple.

## Le problème
Consulter et ajouter un rappel oblige à ouvrir l'application Rappels.

## Ce que ça fait vraiment
Affiche, crée et modifie les rappels, synchronisés avec Apple Rappels.
Saisie en langage naturel des dates, listes et tags, recherche et raccourci global.

## Comment c'est branché
```mermaid
flowchart TD
  del["AppDelegate.swift"] --> views["Views/"]
  cmd["AppCommands.swift"] --> views
  views --> models["Models/"]
  views --> serv["Services/"]
  lmain["launcher main.swift"] --> del
```

## Essayer
```bash
brew install --cask reminders-menubar
```

## Coût et pièges
Gratuit, GPL-3.0. macOS 12 ou plus, permission d'accès aux rappels à accorder.

## Ce que ce n'est pas
Pas un gestionnaire de tâches autonome.
Rien hors de macOS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire personnel Mac, sans rapport avec la data.

