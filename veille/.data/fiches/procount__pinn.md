---
schema: 1
depot: procount/pinn
source_readme_sha: 3e5400f3cd4e4ac3
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# procount/pinn

> **Installateur de systèmes** pour Raspberry Pi, version enrichie de NOOBS, pour installer plusieurs OS.

## Le problème
Flasher un OS sur carte SD demande un autre ordinateur et complique le multiboot.

## Ce que ça fait vraiment
On copie PINN sur une carte FAT32, on démarre le Pi, puis on choisit un ou plusieurs systèmes à installer.
Les images sont téléchargées par Ethernet ou Wi-Fi, ou lues depuis une clé USB.
Buildroot construit un mini-système qui porte l'interface Qt de `recovery/`.

## Comment c'est branché
```mermaid
flowchart TD
  build["BUILDME.sh"] --> br["buildroot/"]
  br --> rec["recovery/ interface Qt"]
  rec --> wpa["recovery/wpa_supplicant/"]
  sd["sdcontent/"] --> rec
  cy["cypress3/ config dsi hdmi"] --> br
```

## Essayer
Aucune commande documentée : extraire `pinn-lite.zip` (depuis SourceForge) sur une carte SD formatée en FAT32.

## Coût et pièges
Gratuit ; il faut un Raspberry Pi et une connexion réseau, car aucun OS n'est fourni.
La partition de récupération est réduite au premier démarrage, ce qui est normal.

## Ce que ce n'est pas
Ce n'est pas NOOBS officiel.
Ce n'est pas un système d'exploitation utilisable en soi.

## Alternatives
Aucune alternative nommée dans le README, hormis NOOBS dont il dérive.

## Pour toi
À ignorer : outil de bricolage Raspberry Pi, utile seulement pour un banc de test multi-OS personnel.

