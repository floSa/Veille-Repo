---
schema: 1
depot: tianocore/edk2
source_readme_sha: 955e9300a69684bd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# tianocore/edk2

> **Environnement de développement de firmware** UEFI et PI, multiplateforme, pour ingénieurs système.

## Le problème
Écrire un firmware conforme à UEFI à partir de zéro demande de réimplémenter initialisation, pilotes et protocoles de démarrage.

## Ce que ça fait vraiment
Fournit des paquets pour les phases SEC, PEI et DXE, les pilotes de plateforme Arm et les bibliothèques de sécurité du stockage (AHCI, NVMe, TCG Opal, TPM). Se construit avec plusieurs chaînes d'outils sous Windows et Ubuntu, avec OVMF et un émulateur.

## Comment c'est branché
```mermaid
flowchart TD
  SEC["SEC Entry Sec.c"] --> PEI["Platform PEI"]
  PEI --> DXE["Pilotes DXE"]
  DXE --> CONS["Chargeur OS ou application"]
  AHCI["Pilote sécurité AHCI"] --> PPI["Storage Security PPI"]
  NVME["Pilote sécurité NVMe"] --> PPI
  OPAL["TCG Opal"] --> CORE["TcgStorageCore.c"]
```

## Essayer
```bash
git clone https://github.com/tianocore/edk2.git
cd edk2
git submodule update --init
```

## Coût et pièges
Gratuit. Le besoin réel est une chaîne C (VS, GCC ou CLANG) en plus de Python. Licence principale BSD-2-Clause Plus Patent, avec de nombreux composants sous d'autres licences. Ne pas cloner avec `--recursive`.

## Ce que ce n'est pas
Ce n'est pas un firmware prêt à flasher sur ton PC. Les contributions exigent une signature `Signed-off-by`.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Firmware bas niveau, très loin de la data et de l'IA : ne sert que pour comprendre le démarrage d'une machine.

