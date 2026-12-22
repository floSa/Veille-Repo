---
schema: 1
depot: gibbed/SteamAchievementManager
source_readme_sha: a67d3cead810ccad
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# gibbed/SteamAchievementManager

> **Application de bureau** pour modifier succès et statistiques d'un compte Steam.

## Le problème
Steam ne permet pas de gérer soi-même ses succès et statistiques.

## Ce que ça fait vraiment
Un sélecteur liste les jeux, un gestionnaire affiche succès et statistiques à modifier.
Communique avec le client Steam par une couche d'interfaces natives versionnées.
Code ouvert d'un logiciel diffusé en source fermée depuis 2008.

## Comment c'est branché
```mermaid
flowchart TD
  SC["Client Steam"] --> NW["NativeWrapper.cs"]
  CL["SAM.API/Client.cs"] --> NW
  NW --> CB["Callbacks"]
  CL --> PK["SAM.Picker/GamePicker.cs"]
  CL --> MG["SAM.Game/Manager.cs"]
```

## Essayer
Aucune commande documentée : télécharger la dernière version publiée.

## Coût et pièges
Steam lancé et compte connecté obligatoires. Modifier ses succès se fait à tes risques sur ton compte.

## Ce que ce n'est pas
Pas un outil de sauvegarde ni de suivi de jeu. Aucune affiliation à Valve annoncée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : utilitaire de jeu, sans intérêt professionnel.

