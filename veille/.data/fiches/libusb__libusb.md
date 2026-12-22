---
schema: 1
depot: libusb/libusb
source_readme_sha: 2b7814d3fca2e99e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# libusb/libusb

> **Bibliothèque C** d'accès aux périphériques USB depuis l'espace utilisateur, multiplateforme.

## Le problème
Parler à un périphérique USB demande sinon un pilote propre à chaque système.

## Ce que ça fait vraiment
D'après l'arborescence : une API commune, un cœur indépendant du système et des backends Linux, macOS et Windows, avec branchement à chaud, exemples, fuzzing et tests de charge.

## Comment c'est branché
```mermaid
flowchart TD
  API["libusb.h"] --> CO["core.c"]
  CO --> DE["descriptor.c"]
  CO --> IO["io.c"]
  CO --> LX["linux_usbfs.c"]
  CO --> DW["darwin_usb.c"]
  CO --> WW["windows_winusb.c"]
```

## Essayer
Aucune commande documentée : le README ne contient que son titre.

## Coût et pièges
Gratuit, sous LGPL-2.1. Compilateur C requis ; les droits d'accès au périphérique dépendent du système.

## Ce que ce n'est pas
Ce n'est pas un pilote noyau ni une interface prête à l'emploi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Dépendance de bas niveau, à ne considérer que si tu pilotes un capteur USB en direct.

