---
schema: 1
depot: pookjw/HermesEnabler
source_readme_sha: c007e6ae65369611
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# pookjw/HermesEnabler

> **Application Apple Watch** qui modifie des valeurs système MobileGestalt, pour propriétaires avertis.

## Le problème
Certains réglages internes de watchOS, stockés dans MobileGestalt, ne sont pas exposés à l'utilisateur.
Le README ne précise pas quelle fonction est activée.

## Ce que ça fait vraiment
L'application montre `HermesEnabler2` modifie des valeurs MobileGestalt à partir de fichiers plist, après sauvegarde de l'état d'origine.
L'application iPhone compagnon reçoit ces sauvegardes par WatchConnectivity et les affiche.
Le dossier `Research/` documente la méthode et la récupération.
Versions prises en charge : watchOS 27.0 à 27.3 beta 1 uniquement.

## Comment c'est branché
```mermaid
flowchart TD
  APP["HermesEnabler2App.swift"] --> MODEL["ContentModel.swift"]
  MODEL --> CORE["BQCore.m"]
  CORE --> PLIST["MGDefaults.plist"]
  MODEL --> BACK["BackupView.swift"]
  BACK --> WC["WatchConnectivityManager.swift"]
  WC --> IOS["HermesCompanionApp.swift"]
  IOS --> HIST["BackupHistoryView.swift"]
```

## Essayer
Aucune commande documentée. Le README propose d'installer l'IPA des Releases avec Sideloadly, ou d'ouvrir `HermesEnabler2.xcodeproj` dans Xcode et de lancer sur la montre.

## Coût et pièges
Il faut un iPhone, une Apple Watch compatible et un Apple ID. Garder le même identifiant de bundle à chaque mise à jour.
Restaurer la sauvegarde MobileGestalt avant de supprimer l'application. Usage à vos risques.

## Ce que ce n'est pas
Pas une application de l'App Store ni un outil pris en charge par Apple.
Pas compatible avec les versions hors de la plage annoncée.
La modification de valeurs système peut mal tourner : la sauvegarde est le seul filet documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : bidouille système liée à une plage précise de watchOS, sans aucun rapport avec la data, l'IA ou le MLOps.

