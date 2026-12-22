---
schema: 1
depot: LorisYounger/VPet
source_readme_sha: bab2da8bddefeee2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à clauses commerciales]
verdict: ignorer
---

# LorisYounger/VPet

> **Un animal de bureau animé** pour Windows, intégrable à toute application WPF.

## Le problème
Ajouter un personnage interactif à un logiciel Windows demande animations, logique d'états et système de mods.
Ce socle évite de tout réécrire.

## Ce que ça fait vraiment
L'application héberge le noyau `VPet-Simulator.Core`, avec interactions, nourriture et travaux.
Charge mods et plugins (dossier `mod/0000_core`), diffusés par le Steam Workshop.
Un réglage ChatGPT et un mode multijoueur sont présents.

## Comment c'est branché
```mermaid
flowchart TD
  mw["MainWindow.xaml.cs"] --> gc["Core/Handle/GameCore.cs"]
  gc --> pl["Core/Handle/PetLoader.cs"]
  pl --> gr["Core/Graph/GraphCore.cs"]
  mw --> cm["Function/CoreMOD.cs"]
  cm --> mod["mod/0000_core/info.lps"]
  mw --> uph["Function/UnifiedPluginHost.cs"]
```

## Essayer
Aucune commande : ouvrir `VPet.sln` dans Visual Studio, compiler en `x64`, puis lancer `mklink.bat` en administrateur.
La version jouable est gratuite sur Steam.

## Coût et pièges
Code sous Apache-2.0, mais les animations ont leur propre licence : attribution obligatoire, vente interdite, contact requis en usage commercial.
La banque d'images Zip est interdite en usage commercial.

## Ce que ce n'est pas
Ce n'est pas un assistant IA.
Ce n'est pas multiplateforme : WPF, donc Windows.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : divertissement de bureau en C#, sans apport pour un profil data ou MLOps.

