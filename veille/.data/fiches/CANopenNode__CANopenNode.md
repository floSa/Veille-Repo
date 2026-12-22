---
schema: 1
depot: CANopenNode/CANopenNode
source_readme_sha: 20a90d228a9bc322
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# CANopenNode/CANopenNode

> **Pile** protocolaire CANopen en C pour microcontrôleurs et systèmes embarqués.

## Le problème
Implémenter CANopen (CiA 301) sur un bus CAN à la main est long et exposé aux non-conformités.

## Ce que ça fait vraiment
Fournit dictionnaire d'objets, NMT, heartbeat, PDO, SDO, SYNC, LSS, passerelle et sécurité CiA 304.
Code non bloquant, utilisable avec ou sans système d'exploitation.
Le pilote CAN propre à la cible est à écrire ou à prendre dans un projet associé.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["example/main_blank.c"] --> CO["CANopen.c"]
  CO --> OD["CO_ODinterface.c"]
  CO --> PDO["CO_PDO.c"]
  CO --> SDO["CO_SDOserver.c"]
  CO --> NMT["CO_NMT_Heartbeat.c"]
  CO --> DRV["CO_driver_blank.c"]
```

## Essayer
```bash
git checkout v2.0-master
sudo apt install doxygen graphviz pdf2svg; doxygen > /dev/null
```

## Coût et pièges
Gratuit. L'exemple compile partout mais ne parle à aucun matériel CAN.
L'éditeur de dictionnaire d'objets est un outil externe.

## Ce que ce n'est pas
Pas un micrologiciel prêt à flasher.
La première commande ci-dessus ne sert qu'à revenir à une ancienne version.

## Alternatives
- CANopenLinux : la même pile intégrée à Linux.
- CANopenSTM32 : intégration pour STM32.

## Pour toi
À ignorer sauf projet industriel ou robotique sur bus CAN : c'est de l'embarqué en C.

