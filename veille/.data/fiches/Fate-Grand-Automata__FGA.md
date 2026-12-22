---
schema: 1
depot: Fate-Grand-Automata/FGA
source_readme_sha: 9999d05eea18e35a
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

# Fate-Grand-Automata/FGA

> **Application Android** automatisant les combats répétitifs du jeu FGO, pour joueurs.

## Le problème
Le farm de ressources répète les mêmes combats à la main.

## Ce que ça fait vraiment
Capture l'écran (Media Projection), reconnaît les éléments avec OpenCV et simule des touches par l'accessibilité.
Un bouton flottant lance le script adapté à l'écran courant.
L'application ne modifie pas le jeu.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> SC["scripts/src"]
  APP --> PR["prefs/src"]
  SC --> LA["libautomata/src"]
  PR --> LA
  FL["fastlane/Fastfile"] --> APP
  WK["wiki"] --> APP
```

## Essayer
Aucune commande documentée : télécharger depuis le site, démarrer le service, accorder les permissions, ouvrir FGO et appuyer sur lecture.

## Coût et pièges
Gratuit, MIT, Android 7 ou plus. L'automatisation peut enfreindre les règles du jeu et exposer le compte (non évoqué dans le README).

## Ce que ce n'est pas
Pas un outil pour jouer l'histoire à ta place.
Pas générique : limité à FGO.

## Alternatives
- FGO-Lua : l'original dont celui-ci est le portage, avec limite de durée.

## Pour toi
À ignorer comme outil ; l'architecture vision plus clics n'est qu'un exemple d'automatisation visuelle classique.

