---
schema: 1
depot: Polytoria/polytoria-game
source_readme_sha: f3debaad6cd46eb6
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# Polytoria/polytoria-game

> **Plateforme de jeux 3D multijoueur sur Godot, pour créer et publier des mondes.**

## Le problème
Créer un jeu multijoueur oblige à bâtir le réseau, la synchronisation d'état et l'hébergement.

## Ce que ça fait vraiment
Fournit des outils de création avec architecture serveur-client et réplication d'état.
Les scripts de jeu sont écrits en Luau.
Les mondes se publient sur polytoria.com, accessible sous Windows, macOS et Linux ; le mobile est annoncé.
Le moteur est en C# sur Godot, avec génération de code de synchronisation.

## Comment c'est branché
```mermaid
flowchart TD
  SCN["Polytoria/scenes entry.tscn"] --> SCR["Polytoria/scripts"]
  SCR --> RES["Polytoria/resources"]
  SCR --> ADD["Polytoria/addons"]
  SG["Polytoria.SourceGen"] --> PS["PropSyncGenerator.cs"]
  PS --> SCR
  UT["Polytoria.Tests"] --> SCR
  DM["dm-tests/scripts"] --> SCR
```

## Essayer
Aucune commande documentée. Le README renvoie vers polytoria.com pour créer un compte et télécharger le client.

## Coût et pièges
Compte requis sur la plateforme ; le README ne documente ni tarif ni compilation depuis les sources.
571 issues ouvertes.

## Ce que ce n'est pas
Pas un moteur autonome : il repose sur Godot et sur le service polytoria.com.
La licence MPL-2.0 impose de partager les modifications des fichiers couverts.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : c'est une plateforme de jeu, sans rapport avec la donnée, l'IA ou le MLOps.

