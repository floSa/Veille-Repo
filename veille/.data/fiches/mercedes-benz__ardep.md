---
schema: 1
depot: mercedes-benz/ardep
source_readme_sha: 907c9626597e434c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# mercedes-benz/ardep

> Plateforme matérielle et logicielle Zephyr pour prototyper des équipements automobiles avec CAN et LIN.

## Le problème
Prototyper un calculateur automobile impose d'assembler transceivers, diagnostic et mise à jour du firmware.

## Ce que ça fait vraiment
Carte de développement avec CAN, LIN et débogueur intégré, plus un shield de puissance (6 sorties, 48 V, 3 A).
Framework Zephyr avec diagnostic UDS (ISO 14229) et mise à jour du firmware par UDS.
Exemples et scripts fournis.

## Comment c'est branché
```mermaid
flowchart TD
  HW["hardware/mainboard"] --> BRD["boards/mercedes"]
  BRD --> DRV["drivers/can lin"]
  DRV --> LIB["lib/uds et can_router"]
  MOD["modules/iso14229"] --> LIB
  LIB --> SMP["samples"]
  FL["firmware_loader/src"] --> LIB
```

## Essayer
Aucune commande dans le README : suivre le « Getting Started Guide ».

## Coût et pièges
Le matériel s'achète ou se fabrique ; la campagne Crowd Supply de Frickly Systems était annoncée comme à venir. Il faut connaître Zephyr.

## Ce que ce n'est pas
Ce n'est pas une plateforme certifiée pour la série : c'est un outil de prototypage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : embarqué automobile, hors périmètre sauf si tes données viennent d'un bus CAN.

