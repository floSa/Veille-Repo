---
schema: 1
depot: BinTianqi/OwnDroid
source_readme_sha: 67f8e441b669eedb
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# BinTianqi/OwnDroid

> **Application Android** qui administre un appareil via DevicePolicyManager, pour les utilisateurs avancés.

## Le problème
Les restrictions d'entreprise d'Android (bloquer une application, couper l'USB, geler des comptes) ne sont pas exposées à l'utilisateur.
Sans outil, il faut un MDM ou des commandes ADB à la main.

## Ce que ça fait vraiment
Elle agit comme propriétaire de l'appareil, via Shizuku, Dhizuku, root ou `dpm set-device-owner`, ou dans un profil de travail.
Elle désactive caméra ou captures, suspend et cache des applications, gère permissions, restrictions, utilisateurs et réseaux Wi-Fi.
Une API par Intent, protégée par une clé, permet de scripter ces actions.

## Comment c'est branché
Le rôle interne des sources n'est pas confirmé ; seule l'arborescence est connue.
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> mod["app/build.gradle.kts"]
  root["build.gradle.kts"] --> mod
  ver["gradle/libs.versions.toml"] --> mod
  mod --> src["app/src"]
  mod --> pro["app/proguard-rules.pro"]
  fl["fastlane/metadata"] --> src
```

## Essayer
```bash
./gradlew build
am broadcast -a com.bintianqi.owndroid.action.HIDE -n com.bintianqi.owndroid/.ApiReceiver --es key abcdefg --es package com.example.app
```
La seconde commande s'exécute dans un shell ADB.

## Coût et pièges
Activation refusée si des comptes ou d'autres utilisateurs existent ; MIUI, ColorOS et Samsung ont des limites propres.
Lever les restrictions du profil de travail est à tes risques : un utilisateur créé peut être supprimé au redémarrage.

## Ce que ce n'est pas
Ce n'est pas un MDM de flotte : elle gère l'appareil sur lequel elle est installée.
Elle n'exige pas root, mais certaines fonctions le demandent.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data ou IA : c'est de l'administration de téléphone, sans lien avec les données ou le MLOps.

