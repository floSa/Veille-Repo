---
schema: 1
depot: Swordfish90/Lemuroid
source_readme_sha: d877174fa604829f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Swordfish90/Lemuroid

> **Émulateur Android fondé sur Libretro**, pensé pour la simplicité d'usage des joueurs sur mobile et TV.

## Le problème
Émuler des consoles anciennes sur Android demande souvent de configurer beaucoup de choses.
La navigation et la sauvegarde sont peu intégrées.

## Ce que ça fait vraiment
Scanne et indexe les ROMs, y compris zippées.
Sauvegarde et restaure automatiquement l'état, avec synchronisation cloud.
Offre des commandes tactiles réglables, la manette, le multijoueur local et la simulation d'écran LCD ou CRT.
Compatible Android TV.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["lemuroid-app-ext-play"] --> APP["lemuroid-app"]
  FREE["lemuroid-app-ext-free"] --> APP
  APP --> TI["lemuroid-touchinput"]
  APP --> RS["retrograde-app-shared"]
  RS --> DB["schemas - base Room"]
  RS --> MD["lemuroid-metadata-libretro-db"]
```

## Essayer
Aucune commande documentée. L'application s'installe depuis F-Droid ou Google Play.

## Coût et pièges
Gratuit. Licence GPL-3.0 : toute redistribution modifiée doit rester sous GPL.
610 issues ouvertes.

## Ce que ce n'est pas
Pas un fournisseur de jeux : le README ne décrit aucune ROM incluse.
Pas une bibliothèque d'émulation réutilisable telle quelle.

## Alternatives
Aucune alternative nommée dans le README (il indique seulement être issu de Retrograde).

## Pour toi
À ignorer : application de loisir sur Android, sans lien avec la data, l'IA ou le MLOps.

