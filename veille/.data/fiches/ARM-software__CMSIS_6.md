---
schema: 1
depot: ARM-software/CMSIS_6
source_readme_sha: d399096b56eea052
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# ARM-software/CMSIS_6

> **Couche logicielle standard** d'Arm pour développer sur microcontrôleurs Cortex-M, avec interfaces pilotes et RTOS.

## Le problème
Chaque fabricant de puces expose le matériel à sa façon, ce qui rend le code embarqué peu portable.

## Ce que ça fait vraiment
Fournit les en-têtes CMSIS-Core, les API de pilotes (Driver) et de noyau temps réel (RTOS2), avec leur validation.
Le tout est empaqueté en CMSIS Pack avec la documentation Doxygen.

## Comment c'est branché
```mermaid
flowchart TD
  core["CMSIS/Core"] --> cv["CMSIS/CoreValidation"]
  rtos["CMSIS/RTOS2"] --> cv
  drv["CMSIS/Driver"] --> pdsc["ARM.CMSIS.pdsc"]
  core --> pdsc
  pdsc --> gen["gen_pack.sh"]
  doc["CMSIS/Documentation"] --> gen
```

## Essayer
Aucune commande prête à copier : le README cite les scripts `gen_doc.sh` et `gen_pack.sh`, lancés sous Windows.

## Coût et pièges
Gratuit. La branche main est en développement : utiliser les releases étiquetées. Le pack complet demande doxygen 1.9.6, mscgen et 7-Zip.

## Ce que ce n'est pas
Pas un système temps réel ni une bibliothèque de calcul.
Les noyaux de réseaux de neurones sont dans CMSIS-NN, un autre dépôt.

## Alternatives
- CMSIS-NN : à préférer pour l'inférence sur Cortex-M.
- CMSIS-DSP : à préférer pour le traitement du signal.

## Pour toi
Ignorer : socle embarqué bas niveau ; regarde plutôt CMSIS-NN si tu fais de l'inférence sur microcontrôleur.

