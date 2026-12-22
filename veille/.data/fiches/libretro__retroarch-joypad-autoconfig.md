---
schema: 1
depot: libretro/retroarch-joypad-autoconfig
source_readme_sha: 48bc2afa2658b2e4
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# libretro/retroarch-joypad-autoconfig

> **Base de profils de manettes** pour RetroArch, alimentée par les contributions des utilisateurs.

## Le problème
Chaque manette déclare ses boutons différemment ; les configurer une par une est fastidieux.

## Ce que ça fait vraiment
Stocke des fichiers `.cfg` qui associent boutons physiques et RetroPad virtuel.
Un dossier par pilote d'entrée ; RetroArch choisit selon constructeur, produit et nom.
La CI vérifie l'absence de doublons.

## Comment c'est branché
```mermaid
flowchart TD
  UD["udev"] --> RA["RetroArch"]
  DI["dinput"] --> RA
  XI["xinput"] --> RA
  AN["android"] --> RA
  VR[".verify_duplicate_profiles.rb"] --> CI[".gitlab-ci.yml"]
```

## Essayer
Aucune commande documentée : générer le profil depuis RetroArch (`Save Controller Profile`) puis proposer une pull request.

## Coût et pièges
Gratuit. Ne soumettre que des profils de manettes possédées, sans doublon du triplet constructeur, produit et nom.

## Ce que ce n'est pas
Pas un logiciel : ce ne sont que des fichiers de configuration.
Sans RetroArch, ils n'ont pas d'usage direct.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : données de configuration de jeu, sans intérêt pour un profil data ou MLOps.

