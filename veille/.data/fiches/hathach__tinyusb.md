---
schema: 1
depot: hathach/tinyusb
source_readme_sha: dcc4b717ea948b88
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

# hathach/tinyusb

> **Une pile USB hôte et périphérique en C** pour microcontrôleurs, destinée aux développeurs embarqués.

## Le problème
Écrire la gestion USB d'un microcontrôleur, avec ses interruptions et ses classes, est long et source de bogues.
Chaque puce a ses particularités.

## Ce que ça fait vraiment
Implémente les rôles hôte et périphérique avec des classes CDC, HID, MSC, MIDI, audio et autres.
N'alloue pas de mémoire dynamique et reporte les interruptions vers des tâches.
Fonctionne sans OS ou avec FreeRTOS, RT-Thread et Mynewt, sur plus de 50 familles de microcontrôleurs.
Le support Power Delivery est au tout début.

## Comment c'est branché
```mermaid
flowchart TD
  api["src/tusb.h"] --> run["src/tusb.c"]
  run --> osal["src/osal/osal.h"]
  run --> dev["src/device/usbd.c"]
  run --> host["src/host/usbh.c"]
  dev --> cdc["class/cdc/cdc_device.c"]
  host --> hub["src/host/hub.c"]
  port["portable/synopsys/dwc2"] --> dev
```

## Essayer
Aucune commande dans l'extrait du README ; voir le guide Getting Started et l'exemple `cdc_msc`.

## Coût et pièges
Gratuit ; il faut une carte et une chaîne de compilation C. Certaines familles ont des limites connues (pertes en isochrone sur plusieurs puces WCH).

## Ce que ce n'est pas
Ce n'est pas un pilote côté PC.
La prise en charge varie selon la puce : consulter le tableau avant de choisir.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, sauf projet de capteur ou périphérique embarqué pour collecter des données : c'est de l'ingénierie matérielle.

