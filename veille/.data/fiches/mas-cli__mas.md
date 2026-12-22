---
schema: 1
depot: mas-cli/mas
source_readme_sha: 4eb40cf7d9e1689b
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# mas-cli/mas

> **Ligne de commande** du Mac App Store, pour scripter installations et mises à jour.

## Le problème
Installer et mettre à jour des applications de l'App Store à la main ne s'automatise pas.

## Ce que ça fait vraiment
Recherche, installe, met à jour et désinstalle des applications, avec sortie JSON pour plusieurs commandes.
La détection des mises à jour a un mode rapide approximatif et un mode exact plus lent.
L'installation passe par les frameworks privés CommerceKit et StoreFoundation.
S'intègre à Homebrew Bundle et Topgrade.

## Comment c'est branché
```mermaid
flowchart TD
  MA["MAS.swift"] --> IN["MAS.Install.swift"]
  MA --> SR["MAS.Search.swift"]
  MA --> UP["MAS.Update.swift"]
  SR --> CA["CatalogApp.swift"]
  IN --> CK["CommerceKit"]
  IN --> SF["StoreFoundation"]
```

## Essayer
```bash
brew install mas
mas --help
man mas
```

## Coût et pièges
Compte Apple et droits root requis pour installer ; Spotlight doit indexer les applications.
Le mode `--accurate` peut bloquer au-delà d'une centaine d'applications, et les achats payants sont impossibles.

## Ce que ce n'est pas
Ne gère ni les logiciels système (voir `softwareupdate`) ni les applications iOS et iPadOS.
Ne fonctionne que sur macOS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf pour provisionner des Mac par script, ce qui reste en marge du MLOps.

