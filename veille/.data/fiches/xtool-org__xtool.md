---
schema: 1
depot: xtool-org/xtool
source_readme_sha: a5ad69e621ea705d
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# xtool-org/xtool

> **Remplaçant de Xcode** pour compiler et installer des applications iOS depuis Linux ou WSL.

## Le problème
Développer pour iOS impose d'ordinaire un Mac avec Xcode.

## Ce que ça fait vraiment
Il construit un paquet SwiftPM en application iOS.
Il signe puis installe l'application sur un appareil.
Il dialogue avec les services développeur d'Apple et fournit la bibliothèque `XKit`.

## Comment c'est branché
```mermaid
flowchart TD
  XT["XTool.swift"] --> DV["DevCommand.swift"]
  DV --> PK["Packer.swift"]
  DV --> DS["DeveloperServices"]
  DS --> GS["GrandSlamClient.swift"]
  XT --> IN["InstallCommand.swift"]
  IN --> SG["RCodesignSigner.swift"]
  SG --> AI["AppInstaller.swift"]
```

## Essayer
```bash
xtool --help
```
L'installation est décrite dans la documentation liée, sans commande dans le README.

## Coût et pièges
Il faut un identifiant Apple, un SDK Darwin et un appareil. Les limites du compte gratuit ne sont pas documentées ici.

## Ce que ce n'est pas
Pas un éditeur ni un simulateur iOS.
Les projets Xcode classiques ne sont pas l'objet : on travaille en SwiftPM.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : le développement iOS natif sort d'un profil data ou MLOps.

