---
schema: 1
depot: HarbourMasters/Shipwright
source_readme_sha: f195cf234beef2e3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# HarbourMasters/Shipwright

> **Portage PC** d'Ocarina of Time, pour les joueurs possédant une ROM légalement acquise.

## Le problème
Le jeu d'origine est lié à sa console : résolution, contrôles et modding sont limités.
Ce portage le fait tourner nativement sur ordinateur.

## Ce que ça fait vraiment
S'appuie sur la décompilation d'OoT et la bibliothèque libultraship, qui imite libultra.
Extrait les assets de la ROM fournie vers une archive .o2r.
Rendu DirectX 11, OpenGL ou Metal, et mods d'assets en .otr.
Sauvegardes d'état, plein écran et synthèse vocale.

## Comment c'est branché
```mermaid
flowchart TD
  CMK["CMakeLists.txt"] --> SRC["soh/src"]
  CMK --> SOH["soh/soh"]
  CMK --> CM2["soh/CMake"]
  SOH --> SRC
  SRC --> INC["soh/include"]
  ROM["ROM utilisateur"] --> SOH
```

## Essayer
```bash
chmod +x soh.appimage
./soh.appimage
```
Télécharger d'abord la version depuis Releases ; l'extraction du zip suffit sous Windows.

## Coût et pièges
Gratuit, mais il faut sa propre ROM d'une version prise en charge, vérifiable par hash SHA1.
Licence non identifiée par GitHub ; aucun asset protégé n'est fourni.

## Ce que ce n'est pas
Ce n'est pas un émulateur ni un jeu complet livré prêt à jouer.
Le projet ne tolère pas le piratage, et les builds d'intégration continue peuvent planter.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : loisir rétro sans rapport avec la data ou l'IA, et un cadre juridique lié à la détention du jeu.

