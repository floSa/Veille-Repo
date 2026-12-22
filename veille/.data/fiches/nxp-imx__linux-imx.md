---
schema: 1
depot: nxp-imx/linux-imx
source_readme_sha: f7e4f27644a74421
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# nxp-imx/linux-imx

> **Noyau Linux maintenu par NXP** pour ses processeurs i.MX, destiné aux développeurs embarqués.

## Le problème
Le noyau principal ne couvre pas toujours à temps tous les périphériques d'un processeur embarqué.

## Ce que ça fait vraiment
Fournit la branche du noyau adaptée aux i.MX, avec pilotes, descriptions matérielles et audio embarqué.
La configuration guide la compilation pour l'architecture ARM ou ARM64 visée.
Le reste est le noyau Linux habituel : ordonnanceur, fichiers, réseau, sécurité.

## Comment c'est branché
```mermaid
flowchart TD
  kc["Kconfig"] --> mk["Makefile et Kbuild"]
  mk --> arch["arch/arm et arch/arm64"]
  dt["include/dt-bindings"] --> arch
  arch --> kern["kernel/"]
  kern --> drv["drivers/"]
  drv --> snd["sound/soc"]
```

## Essayer
```bash
make htmldocs
make pdfdocs
```

## Coût et pièges
Chaîne de compilation croisée et matériel i.MX nécessaires ; voir `Documentation/process/changes.rst`.
Le README est celui du noyau générique : rien de spécifique à NXP n'y est documenté.

## Ce que ce n'est pas
Pas le noyau principal de Linux ni une distribution.
Pas une documentation d'installation des cartes NXP.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : n'intéresse que si tu déploies de l'inférence sur une carte NXP i.MX précise.

