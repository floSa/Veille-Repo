---
schema: 1
depot: abduznik/Freegosy
source_readme_sha: 14821f209cedef4d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# abduznik/Freegosy

> **Client Flutter pour parcourir une bibliothèque RomM et lancer les jeux en émulateur.**

## Le problème
Télécharger des ROM, configurer les émulateurs et synchroniser les sauvegardes se fait à la main.

## Ce que ça fait vraiment
Parcourt et filtre la bibliothèque RomM, télécharge et lance les jeux.
Installe et met à jour les émulateurs, gère les cœurs RetroArch et les BIOS.
Synchronise les sauvegardes dans les deux sens.
Un mode sans fenêtre expose des commandes avec sortie JSON.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  CLI["mode headless"] --> APP["app Freegosy"]
  APP --> ROMM["serveur RomM"]
  APP --> DL["téléchargement des ROM"]
  APP --> EMU["émulateurs et RetroArch"]
  EMU --> SAVE["file de synchronisation"]
  SAVE --> ROMM
```

## Essayer
```bash
nix run github:abduznik/Freegosy
freegosy --headless doctor
```

## Coût et pièges
Un serveur RomM est indispensable.
Windows Defender peut signaler l'exécutable non signé ; vérifier l'empreinte SHA-256. Les droits sur les ROM et BIOS sont à ta charge.

## Ce que ce n'est pas
Pas un émulateur ni une source de jeux.
Plusieurs émulateurs n'ont qu'un support partiel.

## Alternatives
Aucun autre dépôt nommé avec lien ; Argosy est cité comme équivalent Android.

## Pour toi
À ignorer pour le travail ; la sortie JSON avec codes de retour est toutefois un bon modèle pour une CLI pilotable par agent.

