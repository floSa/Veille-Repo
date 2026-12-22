---
schema: 1
depot: PeterCxy/Shelter
source_readme_sha: e5da32ac66ae2dd8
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

# PeterCxy/Shelter

> **Isole ou duplique des applications Android** grâce au profil professionnel du système.

## Le problème
Une application intrusive accède aux mêmes données que le reste du téléphone, et on ne peut pas l'installer deux fois.

## Ce que ça fait vraiment
Installe des applications dans un profil de travail, les « gèle » pour les empêcher de tourner, permet deux copies.
Un service fait passer les fichiers entre les deux profils.

## Comment c'est branché
```mermaid
flowchart TD
  SW["SetupWizardActivity"] --> DA["ShelterDeviceAdminReceiver"]
  MA["MainActivity"] --> AL["AppListFragment"]
  AL --> AIDL["IShelterService.aidl"]
  AIDL --> SS["ShelterService"]
  FZ["FreezeService"] --> SS
  FS["FileShuttleService"] --> CD["CrossProfileDocumentsProvider"]
```

## Essayer
Aucune commande documentée ; installation par F-Droid.

## Coût et pièges
Gratuit. Désinstaller demande de supprimer d'abord le profil de travail ; les deux canaux F-Droid ont des signatures différentes.

## Ce que ce n'est pas
Pas plus sûr que le profil professionnel du constructeur. En mode maintenance : peu de nouveautés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour le travail : outil de vie privée personnelle sur téléphone.

