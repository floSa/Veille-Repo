---
schema: 1
depot: seerge/g-helper
source_readme_sha: 0acf4eed0aa67db1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# seerge/g-helper

> **Alternative légère** à Armoury Crate pour piloter les ordinateurs portables Asus sous Windows.

## Le problème
L'utilitaire constructeur est lourd pour changer de mode, de GPU ou de courbe de ventilation.

## Ce que ça fait vraiment
Un seul exécutable règle modes de performance, GPU, rafraîchissement, batterie et éclairage.
Il passe par l'interface ASUS System Control Interface et les modes stockés dans le BIOS.
Il affiche une surcouche FPS et températures et gère la ROG Ally.

## Comment c'est branché
```mermaid
flowchart TD
  SET["Settings.cs"] --> MC["ModeControl.cs"]
  SET --> GPU["GPUModeControl.cs"]
  INP["InputDispatcher.cs"] --> MC
  MC --> ACPI["AsusACPI.cs"]
  GPU --> ACPI
  OVL["HardwareOverlay.cs"] --> HC["HardwareControl.cs"]
```

## Essayer
Aucune commande documentée : télécharger l'exécutable depuis les releases.

## Coût et pièges
Gratuit, matériel Asus requis. Le README avertit qu'un mauvais usage peut provoquer de l'instabilité.

## Ce que ce n'est pas
Ni pilote ni firmware, et il n'améliore pas les performances à réglages égaux.
Aucun support d'autres marques.

## Alternatives
Aucune alternative nommée dans le README hormis l'outil constructeur.

## Pour toi
Ignorer sauf si ton portable est un Asus : c'est un utilitaire matériel, sans lien avec la data ou l'IA.

