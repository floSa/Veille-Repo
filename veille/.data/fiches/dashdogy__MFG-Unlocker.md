---
schema: 1
depot: dashdogy/MFG-Unlocker
source_readme_sha: 08f2a8cf24e2c6a0
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# dashdogy/MFG-Unlocker

> **DLL Windows** ajoutant la génération multi-images DLSS ou XeSS aux jeux, pour joueurs PC.

## Le problème
La génération multi-images est réservée à certaines cartes et à certains jeux, avec des réglages limités.
Un joueur équipé d'une carte plus ancienne n'y a pas accès.

## Ce que ça fait vraiment
Une DLL posée à côté de l'exécutable du jeu débloque les multiplicateurs DLSS (jusqu'à 6x, mode dynamique) sur RTX 20 à 50.
Elle ajoute XeSS MFG sur NVIDIA, AMD et Intel (mode autonome expérimental) et DLSS 5 dans certains jeux.
Un menu s'ouvre en jeu avec Retour arrière. Sur RTX 50, elle n'ajoute que les commandes.

## Comment c'est branché
```mermaid
flowchart TD
  ED["entry_detour.cpp"] --> SM["single_module.cpp"]
  SM --> PAT["patcher.cpp"]
  PAT --> NP["nvidia_mfg_policy.cpp"]
  NP --> D5["dlss5.cpp"]
  SM --> XM["xess/xess_mod.cpp"]
  SM --> OD["overlay_dx12.cpp"]
  SM --> OPT["optiscaler_host.cpp"]
```

## Essayer
Aucune commande documentée. Télécharger le zip des Releases, renommer `MFGUnlocker.dll` en `version.dll` ou `winmm.dll` selon le jeu, la placer à côté de l'exécutable, puis activer Frame Generation.

## Coût et pièges
Gratuit. Windows x64 et carte compatible ; DLSS MFG exige une intégration Streamline déjà présente dans le jeu.
Non pris en charge dans les jeux avec anti-triche.

## Ce que ce n'est pas
Pas une garantie de fluidité : le maximum affiché n'est pas forcément applicable par le pipeline actif.
Pas un produit NVIDIA ni Intel.

## Alternatives
- OptiScaler : à préférer (ou combiner) pour gérer l'upscaling et la génération d'images dans un même outil.

## Pour toi
À ignorer pour un profil data / IA : c'est un mod de jeu qui n'apporte rien à l'entraînement ni à l'inférence.

