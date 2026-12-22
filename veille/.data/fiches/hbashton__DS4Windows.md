---
schema: 1
depot: hbashton/DS4Windows
source_readme_sha: 74336c3fc82a98e5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# hbashton/DS4Windows

> **Fork de DS4Windows** pour remapper des manettes PlayStation et Switch sur PC sous Windows.

## Le problème
Les jeux PC exploitent mal les retours haptiques et les manettes non Xbox, surtout en Bluetooth.

## Ce que ça fait vraiment
Remappe boutons, macros et gyroscope, avec profils par jeu activés automatiquement.
Émule Xbox 360, Xbox One/Series, DualShock 4, DualSense et Switch 2 Pro.
Transmet les haptiques DualSense en Bluetooth et convertit l'audio en vibrations.
Fenêtres `DS4Forms`, logique `DS4Control`, lecture des périphériques par `DS4Library`.

## Comment c'est branché
```mermaid
flowchart TD
  AP["App.xaml.cs"] --> FO["DS4Forms (WPF)"]
  FO --> CT["DS4Control"]
  CT --> LB["DS4Library/DS4Device.cs"]
  FO --> TR["Translations/Strings.*.resx"]
  TS["DS4WindowsTests"] --> CT
  PK["installer/Product.wxs"] --> AP
```

## Essayer
Aucune commande documentée : installer l'exécutable x64 depuis les Releases, puis choisir un profil.

## Coût et pièges
Windows 10 ou 11 x64 et runtime Visual C++. L'installation ajoute le backend VIIPER, un pilote USB/IP et HidHide.
Les builds actuels sont des candidates à la publication ; certaines fonctions exigent le support du jeu.

## Ce que ce n'est pas
Pas un produit Sony ni Nintendo.
L'adaptation aux moteurs Nintendo ne reproduit pas la résistance des gâchettes adaptatives.

## Alternatives
- Jays2Kings, Ryochan7 et Schmaldeo : travaux d'origine cités, sans comparaison dans le README.

## Pour toi
Ignorer : pilotage de manettes de jeu, sans rapport avec un profil data ou MLOps.

