---
schema: 1
depot: Pronwan/rustplus-desktop
source_readme_sha: a9d05746ab427ab3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, télémétrie, dépend d'un SaaS]
verdict: ignorer
---

# Pronwan/rustplus-desktop

> **Application Windows non officielle pour suivre son serveur Rust depuis le PC.**

## Le problème
L'application compagnon de Rust se consulte sur téléphone.
Carte, alarmes et appareils connectés sont peu pratiques en jeu.

## Ce que ça fait vraiment
Appaire des serveurs, affiche la carte et les événements, pilote les appareils connectés.
Ajoute constructeurs de base et de bateau, widgets superposés, compagnon IA et intégrations Alexa, Discord ou Telegram.
Des fonctions passent par un service cloud.

## Comment c'est branché
```mermaid
flowchart TD
  SLN["RustPlusDesk.sln"] --> APP["src/RustPlusDesktop"]
  PROPS["Directory.Build.props"] --> APP
  TEST["RustPlusDesktop.Tests"] --> APP
  BUILD["tools/build.cmd"] --> SLN
  VER["bump-version.mjs"] --> ISS["Setup.iss"]
  ISS --> APP
```

## Essayer
Aucune commande documentée dans le README : télécharger `RustPlusDesk-Setup.exe` depuis les releases.

## Coût et pièges
Certaines fonctions sont réservées à l'offre payante. Le compagnon IA utilise ta propre clé. Une télémétrie des plantages au démarrage est mentionnée.

## Ce que ce n'est pas
Ce n'est pas affilié à Facepunch, qui a demandé le retrait de certaines fonctions.
Windows uniquement.

## Alternatives
Aucune citée comme alternative dans le README.

## Pour toi
À ignorer : outil de jeu, sans lien avec la data ou l'IA au-delà d'un assistant embarqué.

