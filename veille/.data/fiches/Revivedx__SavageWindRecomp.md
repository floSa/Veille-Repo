---
schema: 1
depot: Revivedx/SavageWindRecomp
source_readme_sha: 4e1b859d797cd28f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# Revivedx/SavageWindRecomp

> **Recompilation statique** de Breath of the Wild en application PC, depuis votre propre copie.

## Le problème
Le jeu Switch est bridé en résolution et en images par seconde.
Ce projet le fait tourner nativement sur Windows, Linux et macOS Apple Silicon.

## Ce que ça fait vraiment
Recompile localement le code du jeu à partir de vos fichiers, version 1.9.0 requise.
Ajoute 30 à 360 images par seconde, 4K, upscaling, mods et sauvegardes par profil.
Un runtime émule services et rendu de la console.
Presque tout le code est écrit par une IA, dirigée et relue par un humain.

## Comment c'est branché
```mermaid
flowchart TD
  TL["tools"] --> MK["Makefile"]
  MK --> SV["runtime/services"]
  SV --> HLE["runtime/hle"]
  HLE --> NVN["runtime/nvn"]
  FFX["third_party/FidelityFX"] --> NVN
  IM["third_party/imgui"] --> UI["runtime/ui"]
```

## Essayer
Aucune commande documentée : télécharger la release (zip, AppImage ou dmg), la lancer et choisir le dossier du jeu extrait.

## Coût et pièges
GPU Vulkan 1.3, 8 Go de RAM, environ 20 Go de disque, environ 15 minutes de recompilation.
Aucun fichier de jeu fourni ; les builds produits contiennent du code Nintendo et ne se partagent pas.

## Ce que ce n'est pas
C'est une bêta : bugs, plantages et mécaniques cassées au-delà de 30 images par seconde.
Projet de fans non affilié à Nintendo, avec un seul validateur.

## Alternatives
LAS Recomp : projet antérieur cité, construit de la même façon, sur un autre jeu.

## Pour toi
À ignorer comme outil ; seul intérêt, un cas d'étude de gros projet écrit par agent de code avec relecture humaine.

