---
schema: 1
depot: Community-A-4E/community-a4e-c
source_readme_sha: 4cfd510a4d8c3a46
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# Community-A-4E/community-a4e-c

> **Mod d'avion** A-4E Skyhawk pour le simulateur DCS World, gratuit et communautaire.

## Le problème
DCS World ne propose pas cet avion d'attaque léger dans ce mod communautaire sans l'installer soi-même.
Une mauvaise installation casse la reconnaissance du module ou le contrôle d'intégrité en multijoueur.

## Ce que ça fait vraiment
Il ajoute un cockpit cliquable, un modèle de vol externe, l'appontage, le ravitaillement en vol et de nombreux systèmes radio et radar.
Scripts Lua pour le cockpit, modèle de vol en C++ compilé dans `Scooter.dll`.
Un manuel PDF et kneeboard est fourni.

## Comment c'est branché
```mermaid
flowchart TD
  ENT["A-4E-C/entry.lua"] --> DEV["devices.lua"]
  DEV --> SYS["Cockpit/Scripts/Systems"]
  FMS["ExternalFM/FM"] --> DLL["bin/Scooter.dll"]
  DLL --> SYS
  SYS --> SND["A-4E-C/Sounds"]
  ENT --> WPN["A4E_Weapons.lua"]
```

## Essayer
Aucune commande documentée : télécharger la release et copier le dossier dans `Saved Games\DCS`.

## Coût et pièges
Environ 1 Go, DCS World requis. Ne jamais copier dans le dossier d'installation du jeu.
Incompatible avec certains mods d'hélicoptères ; aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un module officiel Eagle Dynamics.
Le dépôt GitHub n'est pas le paquet à installer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : mod de simulation de vol, hors de tout usage data ou IA.

