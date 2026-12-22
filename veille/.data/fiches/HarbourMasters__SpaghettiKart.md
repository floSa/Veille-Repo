---
schema: 1
depot: HarbourMasters/SpaghettiKart
source_readme_sha: 34c7ce557ea1dfa6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# HarbourMasters/SpaghettiKart

> **Portage PC** de Mario Kart 64 issu d'une décompilation, pour joueurs possédant la ROM.

## Le problème
Le jeu d'origine ne tourne pas nativement sur les machines actuelles.

## Ce que ça fait vraiment
Extrait les assets de ta ROM américaine vers un fichier O2R, puis lance le jeu sous Windows, Linux, macOS ou Switch.
Rendu DirectX 11, OpenGL ou Metal, commandes clavier et manette, mods au format `.o2r` ou `.zip`.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> PORT["src/port"]
  EX["extract_assets.py"] --> YM["yamls/us"]
  YM --> MD["models/tracks"]
  MD --> ENG["src/engine"]
  ENG --> ACT["src/actors"]
  ENG --> PORT
  PORT --> AUD["src/audio"]
```

## Essayer
Aucune commande documentée. Vérifier la ROM (SHA-1 indiqué dans le README), télécharger une version, lancer `Spaghettify.exe` ou `spaghetti.appimage` et choisir la ROM.

## Coût et pièges
Gratuit, mais tu dois fournir ta propre copie du jeu au format `.z64`. Aucune licence déclarée.
Sous Linux, installer `zenity` ou `kdialog`. Les archives `.otr` ne sont pas acceptées.

## Ce que ce n'est pas
Pas un jeu livré avec ses contenus ni un produit Nintendo.
Les builds nocturnes peuvent planter.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est un portage de jeu, sans apport data / IA, et le statut juridique reste flou.

