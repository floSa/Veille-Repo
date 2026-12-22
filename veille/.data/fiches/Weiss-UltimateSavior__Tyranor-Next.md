---
schema: 1
depot: Weiss-UltimateSavior/Tyranor-Next
source_readme_sha: f9fdb82f137bf545
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Weiss-UltimateSavior/Tyranor-Next

> **Émulateur Android de visual novels** multi-moteurs, pour joueurs possédant leurs fichiers de jeu.

## Le problème
Chaque moteur de visual novel demande normalement son propre lecteur.

## Ce que ça fait vraiment
Il détecte le moteur d'un jeu et le lance avec un runtime natif, web ou un module externe.
Il gère bibliothèque, jaquettes, sauvegardes et super-résolution d'image.
L'application Compose délègue aux moteurs du dossier `engine`.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> ENG["engine/src"]
  ENG --> X4["engine/xsystem4"]
  ENG --> X35["engine/xsystem35"]
  ENG --> RS["engine/rust"]
  ENG --> PAT["engine/patches"]
```

## Essayer
```bash
./gradlew assembleDebug --no-daemon
./gradlew testDebugUnitTest --no-daemon
```

## Coût et pièges
Android 8 et ARM 64 bits. Certains moteurs demandent des modules ou émulateurs externes.
Le code vient en partie d'une réécriture par rétro-ingénierie de Tyranor.

## Ce que ce n'est pas
Aucun jeu n'est fourni.
La compatibilité dépend de la version du moteur et du chiffrement du jeu.

## Alternatives
Aucune nommée comme remplacement.

## Pour toi
À ignorer, car c'est un émulateur de jeux sans rapport avec la data.

