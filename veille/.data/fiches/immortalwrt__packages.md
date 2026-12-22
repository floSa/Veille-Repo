---
schema: 1
depot: immortalwrt/packages
source_readme_sha: 8b81c7941f2ae231
ecrite_le: 2026-12-22
nature: liste
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# immortalwrt/packages

> **Flux de recettes de paquets pour compiler des logiciels sur routeurs OpenWrt.**

## Le problème
Compiler un logiciel pour un routeur exige des recettes et des correctifs adaptés.

## Ce que ça fait vraiment
Range des Makefile et des correctifs par catégorie : réseau, langages, bibliothèques, multimédia.
Se greffe sur un buildroot OpenWrt via les scripts feeds.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> N["net/"]
  R --> LA["lang/"]
  N --> LI["libs/"]
  LA --> LI
  D["devel/"] --> LA
  MM["multimedia/"] --> LI
```

## Essayer
```bash
./scripts/feeds update packages
./scripts/feeds install -a -p packages
```

## Coût et pièges
Il faut un buildroot OpenWrt ou le SDK.

## Ce que ce n'est pas
Pas un système complet ni un dépôt de binaires à parcourir.
Le README ne décrit pas ce qui distingue ce fork.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : empaquetage pour routeurs, hors sujet sauf projet embarqué.

