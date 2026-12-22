---
schema: 1
depot: BrandonKowalski/slot
source_readme_sha: 26ccc81a63011e8c
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# BrandonKowalski/slot

> **Interface de console centrée Game Boy pour l'Anbernic RG SP.**

## Le problème
L'auteur voulait retrouver la sensation d'une GBA SP sur une console portable récente.

## Ce que ça fait vraiment
Interface en Rust qui lance les jeux GBA, GBC et GB avec des cœurs d'émulation existants comme mGBA et gpSP. Des scripts la démarrent sur l'appareil ; un outil web et un guide l'accompagnent. Le frontend a été écrit par Claude et relu par l'auteur.

## Comment c'est branché
```mermaid
flowchart TD
  CARD["card/System"] --> SLOT["crates/slot"]
  SLOT --> UI["slot-ui"]
  UI --> GFX["slot-gfx"]
  SLOT --> STORE["slot-store"]
  SLOT --> RETRO["slot-retro"]
  RETRO --> MGBA["cores/mgba"]
  RETRO --> GPSP["cores/gpsp"]
```

## Essayer
Aucune commande documentée : le README renvoie au guide sur slot-cfw.fyi.

## Coût et pièges
Il faut un Anbernic RG SP. Les ROM doivent être décompressées : ni `.zip` ni `.7z`.

## Ce que ce n'est pas
Ce n'est pas un émulateur nouveau ni un système multi-consoles. Aucune ROM n'est mentionnée comme fournie.

## Alternatives
Aucune nommée : mGBA et gpSP sont les cœurs utilisés.

## Pour toi
Ignorer, car c'est un projet de loisir pour une console précise, sans apport data ou IA.

