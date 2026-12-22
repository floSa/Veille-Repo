---
schema: 1
depot: Interkarma/daggerfall-unity
source_readme_sha: b6afef8ae0d4f51a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Interkarma/daggerfall-unity

> Recréation libre du jeu Daggerfall dans le moteur Unity, pour joueurs et moddeurs.

## Le problème
Le jeu DOS d'origine demande de l'émulation et vieillit mal.
Il est difficile à modifier.

## Ce que ça fait vraiment
Rejoue Daggerfall nativement sous Windows, Linux et macOS, avec des correctifs et du confort.
Propose un mode rétro, l'écran large et une prise en charge étendue des mods.
L'architecture fournie ne décrit que le paquet de post-traitement d'image embarqué, pas la logique de jeu.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["Packages/manifest.json"] --> LAY["PostProcessLayer.cs"]
  VOL["PostProcessVolume.cs"] --> PRO["PostProcessProfile.cs"]
  PRO --> EFF["Effects"]
  LAY --> EFF
  EFF --> UBER["Uber.shader"]
```

## Essayer
Aucune commande documentée : décompresser la version publiée et pointer vers le jeu DOS.

## Coût et pièges
Gratuit, mais une copie du Daggerfall DOS est nécessaire pour les ressources (disponible gratuitement sur Steam).
Les mods peuvent relever la configuration requise ou rendre le jeu instable.

## Ce que ce n'est pas
Ce n'est pas un jeu complet autonome : sans les fichiers d'origine, rien ne tourne.
Les mods présentés sont hébergés à part, sur Nexus.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet de jeu, sans composant utile à un travail data, IA ou MLOps.

