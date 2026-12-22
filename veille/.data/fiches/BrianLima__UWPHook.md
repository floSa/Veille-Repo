---
schema: 1
depot: BrianLima/UWPHook
source_readme_sha: 1d6369cf76ed6244
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# BrianLima/UWPHook

> **Utilitaire** Windows qui ajoute les jeux Microsoft Store et Game Pass à Steam.

## Le problème
Steam ne voit pas les applications UWP et n'affiche pas le jeu en cours.

## Ce que ça fait vraiment
Liste les applications UWP et Game Pass installées par un script PowerShell.
Exporte la sélection comme raccourcis Steam.
Peut télécharger les visuels depuis SteamGridDB.

## Comment c'est branché
```mermaid
flowchart TD
  GW["GamesWindow.xaml.cs"] --> AM["AppManager.cs"]
  AM --> SCM["ScriptManager.cs"]
  SCM --> PS["GetAUMIDScript.ps1"]
  GW --> SM["SteamManager.cs"]
  SM --> SG["SteamGridDbApi.cs"]
```

## Essayer
Aucune commande documentée. Télécharger la dernière version, charger les applications puis exporter vers Steam.

## Coût et pièges
Gratuit ; une clé SteamGridDB est nécessaire pour les visuels.
L'auteur prévient que tout changement de Valve ou Microsoft peut le casser.

## Ce que ce n'est pas
Ne rend pas tous les jeux compatibles.
Windows uniquement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : confort de joueur sous Windows, sans usage professionnel.

