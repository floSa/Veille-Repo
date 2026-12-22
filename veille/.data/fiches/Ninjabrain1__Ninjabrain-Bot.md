---
schema: 1
depot: Ninjabrain1/Ninjabrain-Bot
source_readme_sha: 1b688cef6f582161
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Ninjabrain1/Ninjabrain-Bot

> **Calculateur de forteresse** pour le speedrun Minecraft, par inférence bayésienne.

## Le problème
La triangulation classique suppose des visées parfaites et se trompe à longue distance.

## Ce que ça fait vraiment
Chaque angle mesuré est traité comme une observation bruitée.
Le théorème de Bayes met à jour la probabilité des chunks candidats après chaque lancer.
Il propose une surcouche OBS, une API HTTP et un calibrage de l'écart type.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml"] --> SM["src/main"]
  POM --> ST["src/test"]
  SET[".settings"] --> POM
  SM --> ST
  RD["README.md"] --> SM
```

## Essayer
Aucune commande : télécharger le JAR des Releases, le lancer, viser un œil et appuyer sur `F3+C`.

## Coût et pièges
Gratuit, GPL-3.0. Java requis.
Un mouvement pendant le lancer ou un écart type trop bas donne une certitude trompeuse.

## Ce que ce n'est pas
La certitude affichée est une estimation du modèle.
Vérifier les règles de la catégorie avant de soumettre un run.

## Alternatives
Aucune nommée comme dépôt.

## Pour toi
À ignorer comme outil, même si la méthode bayésienne est un bel exemple pédagogique.

