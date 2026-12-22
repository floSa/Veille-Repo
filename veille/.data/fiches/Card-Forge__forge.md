---
schema: 1
depot: Card-Forge/forge
source_readme_sha: 99bb87c38f1c58c3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Card-Forge/forge

> **Moteur de règles Magic: The Gathering jouable contre l'IA, pour les joueurs.**

## Le problème
Tester des decks et des formats demande des adversaires et l'application stricte des règles.
Le jeu papier ne le permet pas seul.

## Ce que ça fait vraiment
Un moteur en Java applique les règles : cartes, joueurs, capacités, déclencheurs.
Modes Aventure et Quête, formats Sealed, Draft, Commander et Cube contre l'IA, jeu en ligne.
Clients bureau, Android et une version iOS à ses débuts.

## Comment c'est branché
```mermaid
flowchart TD
  desktop["Main.java"] --> game["Game.java"]
  mobile["Forge.java"] --> game
  game --> player["Player.java"]
  player --> trigger["Trigger.java"]
  db["CardDb.java"] --> rules["CardRules.java"]
  ai["AiController.java"] --> sim["GameSimulator.java"]
```

## Essayer
Aucune commande documentée : on télécharge une release ou l'APK du snapshot.

## Coût et pièges
Java 17 ou plus sur bureau ; Android 11 et 6 Go de RAM au minimum.
Sur iOS il faut compiler et signer soi-même.

## Ce que ce n'est pas
Ce n'est pas un produit officiel de Wizards of the Coast.
Ce n'est pas un environnement d'apprentissage pour agents : rien n'est documenté en ce sens.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour le travail : un moteur de règles aussi vaste peut intéresser une expérience d'IA de jeu, mais aucune interface prévue pour cela n'est documentée.

