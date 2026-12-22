---
schema: 1
depot: analogdevicesinc/linux
source_readme_sha: fd70c63bc1547dfe
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# analogdevicesinc/linux

> **Branche du noyau Linux** avec pilotes Analog Devices pour FPGA AMD/Xilinx et Raspberry Pi.

## Le problème
Les composants ADI sur ces cartes ont besoin de pilotes et d'une configuration adaptés.
Le README ne détaille pas davantage.

## Ce que ça fait vraiment
C'est un arbre noyau où des options ADI sélectionnent les pilotes (capteurs, convertisseurs, vidéo, audio).
L'arbre matériel décrit la plateforme cible.
La documentation est sur un site externe.

## Comment c'est branché
```mermaid
flowchart TD
  K["Kconfig.adi"] --> M["Makefile"]
  M --> A["arch/arm et arm64"]
  D["include/dt-bindings"] --> A
  A --> C["kernel/"]
  C --> I["drivers/iio"]
  C --> S["sound/soc"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Matériel cible requis et compétences en compilation de noyau.
La licence est à vérifier.

## Ce que ce n'est pas
Ce n'est pas une distribution prête à installer.
Ce n'est pas le noyau principal.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement avec du matériel ADI, hors d'un travail data ou IA.

