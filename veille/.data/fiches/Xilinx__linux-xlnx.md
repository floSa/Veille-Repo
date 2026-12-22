---
schema: 1
depot: Xilinx/linux-xlnx
source_readme_sha: f7e4f27644a74421
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# Xilinx/linux-xlnx

> **Noyau Linux** maintenu par Xilinx pour ses plateformes matérielles embarquées.

## Le problème
Un matériel spécifique a besoin de pilotes et de descriptions que le noyau général ne fournit pas toujours.

## Ce que ça fait vraiment
D'après le code, c'est une branche du noyau avec prise en charge ARM et ARM64 et pilotes associés.
La configuration Kconfig et les descriptions matérielles guident la compilation.
Le README est celui du noyau et ne décrit pas les ajouts Xilinx.

## Comment c'est branché
```mermaid
flowchart TD
  K["Kconfig"] --> M["Makefile et Kbuild"]
  M --> A["arch/arm et arm64"]
  DT["include/dt-bindings"] --> D["drivers"]
  A --> C["kernel"]
  C --> D
  D --> S["sound/soc"]
```

## Essayer
```bash
make htmldocs
```
Génère la documentation ; aucune commande de compilation n'est documentée dans le README.

## Coût et pièges
Gratuit, mais il faut le matériel visé et une chaîne de compilation croisée. Voir Documentation/process/changes.rst.

## Ce que ce n'est pas
Pas une distribution Linux prête à l'emploi ni le noyau amont.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer sauf si tu déploies de l'inférence sur des cartes Xilinx.

