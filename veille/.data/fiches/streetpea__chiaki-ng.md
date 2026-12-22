---
schema: 1
depot: streetpea/chiaki-ng
source_readme_sha: 902660e220efe8b1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# streetpea/chiaki-ng

> **Client libre de lecture à distance** pour PlayStation 4 et 5, sur ordinateur et consoles.

## Le problème
L'application officielle ne couvre pas toutes les plateformes, et le projet Chiaki est en maintenance seule.

## Ce que ça fait vraiment
La bibliothèque C `lib` implémente session, transport Takion et flux vidéo et audio.
Elle est partagée par le client Qt, la ligne de commande, Android et Switch.
Gère pavé tactile et particularités du Steam Deck.

## Comment c'est branché
```mermaid
flowchart TD
  qml["Main.qml"] --> gui["streamsession.cpp"]
  gui --> ses["lib/src/session.c"]
  cli["cli/src/main.c"] --> ses
  and["chiaki-jni.c"] --> ses
  ses --> sc["streamconnection.c"]
  sc --> tak["takion.c"]
```

## Essayer
```bash
winget install --id=StreetPea.chiaki-ng -e
brew install --cask streetpea/streetpea/chiaki-ng
```

## Coût et pièges
Une console PlayStation et un compte PSN ; AGPL-3.0.
Ne télécharger que depuis les sources officielles listées ; chiaki-ng.com n'est pas tenu par le projet.

## Ce que ce n'est pas
Pas un émulateur : la console fait tourner le jeu.
Pas approuvé par Sony.

## Alternatives
- Chiaki : le projet d'origine, désormais en maintenance seule.

## Pour toi
Ignorer pour le métier : un client de jeu à distance.

