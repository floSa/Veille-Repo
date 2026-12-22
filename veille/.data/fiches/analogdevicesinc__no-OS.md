---
schema: 1
depot: analogdevicesinc/no-OS
source_readme_sha: 4ce632f8584be548
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# analogdevicesinc/no-OS

> **Framework bare-metal** d'Analog Devices avec pilotes de composants, pour microcontrôleurs et FPGA.

## Le problème
Sans Linux, intégrer un composant ADI oblige à écrire pilote et code spécifique à chaque microcontrôleur.

## Ce que ça fait vraiment
Il fournit des pilotes indépendants de la plateforme et une couche d'abstraction pour Xilinx, Intel, Maxim, STM32, ADuCM3029 et Raspberry Pi Pico.
Des projets d'exemple se flashent sur des cartes d'évaluation.
Des modules IIO et réseau permettent d'exposer les données.

## Comment c'est branché
```mermaid
flowchart TD
  bc["board_configs/"] --> prj["projects/"]
  prj --> drv["drivers/"]
  drv --> plt["drivers/platform/"]
  drv --> inc["include/no_os_*.h"]
  prj --> iio["iio/"]
  iio --> net["network/"]
```

## Essayer
```bash
git clone https://github.com/analogdevicesinc/no-OS
```
La suite dépend de la plateforme et figure dans le guide de build en ligne.

## Coût et pièges
Gratuit, mais il faut une carte d'évaluation et la chaîne d'outils de la plateforme.
La licence n'est pas identifiée par GitHub ; la branche de release est conseillée pour la stabilité.

## Ce que ce n'est pas
Ce n'est pas un système d'exploitation ni un RTOS.
Les pilotes Linux d'ADI relèvent d'un autre travail.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer hors électronique embarquée ; il ne sert que si ton acquisition de données passe par du matériel ADI.

