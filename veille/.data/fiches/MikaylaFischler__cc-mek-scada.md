---
schema: 1
depot: MikaylaFischler/cc-mek-scada
source_readme_sha: cd62c5437658f416
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# MikaylaFischler/cc-mek-scada

> **Système SCADA** dans Minecraft pour piloter les réacteurs Mekanism avec ComputerCraft.

## Le problème
Surveiller plusieurs réacteurs à fission dans le jeu à la main est risqué.
Un incident peut les détruire.

## Ce que ça fait vraiment
Des PLC et RTU remontent l'état par un protocole inspiré de Modbus à un superviseur.
Le PLC coupe le réacteur en cas de danger ; le coordinateur et les terminaux de poche affichent et commandent.
L'authentification HMAC des messages est en option.

## Comment c'est branché
```mermaid
flowchart TD
  PLC["reactor-plc/plc.lua"] --> CM["comms.lua"]
  RTU["rtu/rtu.lua"] --> MB["modbus.lua"]
  MB --> CM
  CM --> SV["supervisor.lua"]
  SV --> CO["coordinator.lua"]
  CO --> PK["pocket.lua"]
```

## Essayer
```bash
wget https://raw.githubusercontent.com/MikaylaFischler/cc-mek-scada/main/ccmsi.lua
pastebin get sqUN6VUb ccmsi.lua
```

## Coût et pièges
Mods CC: Tweaked et Mekanism 10.1 ou plus.
Code minifié à la publication faute de place sur les ordinateurs de 1 Mo.

## Ce que ce n'est pas
Ce n'est pas un SCADA industriel réel.
Un seul superviseur est géré par installation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet de jeu, même si son découpage en capteurs, supervision et interface illustre bien un SCADA.

