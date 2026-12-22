---
schema: 1
depot: claration/Feather
source_readme_sha: e8d400baeba7e9e4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# claration/Feather

> **Application iOS** de sideloading qui signe et installe des apps avec un certificat développeur.

## Le problème
Installer une application hors de l'App Store demande de la signer soi-même, ce qui passe d'habitude par un ordinateur.

## Ce que ça fait vraiment
Signe et installe des applications depuis l'appareil, avec des certificats de développeur.
Lit les dépôts AltStore et affiche le détail des applications et certificats.
Permet de modifier l'apparence d'une app et d'injecter des fichiers `.deb` ou `.dylib` via Ellekit.
Annonce aucun suivi ni analytique.

## Comment c'est branché
```mermaid
flowchart TD
  APP["FeatherApp.swift"] --> VIEWS["Feather/Views"]
  VIEWS --> BACK["Feather/Backend"]
  BACK --> ZSIGN["Zsign signature"]
  BACK --> KIT["IDeviceKitten installation"]
  BACK --> ALT["AltSourceKit depots AltStore"]
  VIEWS --> NIMBLE["NimbleKit"]
```

## Essayer
Aucune commande documentée : télécharger le dernier `.ipa` depuis les versions publiées.

## Coût et pièges
Il faut un certificat développeur, donc un compte chez Apple selon le cas. Le README ne dit pas comment obtenir ce certificat ni comment installer l'application la première fois.

## Ce que ce n'est pas
Ce n'est pas un magasin d'applications ni un jailbreak. L'injection de modifications dans des apps tierces relève de ta responsabilité, licences comprises.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire iOS personnel sans rapport avec la data, l'IA ou le MLOps.

