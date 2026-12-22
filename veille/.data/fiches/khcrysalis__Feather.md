---
schema: 1
depot: khcrysalis/Feather
source_readme_sha: e8d400baeba7e9e4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# khcrysalis/Feather

> **Signature et installation d'applications** iOS hors App Store, avec certificat développeur.

## Le problème
Installer une IPA hors magasin demande de la signer, souvent depuis un ordinateur.

## Ce que ça fait vraiment
Lit les dépôts AltStore, télécharge, signe sur l'appareil avec zsign, ajuste l'application, injecte des `.deb` et `.dylib`, puis installe via un serveur local.

## Comment c'est branché
```mermaid
flowchart TD
  S["SourcesView.swift"] --> DM["DownloadManager.swift"]
  DM --> ST["Storage.swift"]
  L["LibraryView.swift"] --> SV["SigningView.swift"]
  SV --> SH["SigningHandler.swift"]
  SH --> Z["ZsignHandler.swift"]
  SH --> I["ServerInstaller.swift"]
```

## Essayer
Aucune commande documentée : télécharger le `.ipa` depuis les releases.

## Coût et pièges
Un certificat développeur est nécessaire. Des applications modifiées ou d'origine douteuse peuvent poser des risques.

## Ce que ce n'est pas
Pas un jailbreak ni un magasin d'applications officiel.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : distribution d'applications iOS personnelles, sans lien avec data ou IA.

