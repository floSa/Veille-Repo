---
schema: 1
depot: GLEECBTC/gleec-wallet
source_readme_sha: 3d26d42c8edc0e6d
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# GLEECBTC/gleec-wallet

> **Portefeuille crypto et échange décentralisé en Flutter, sur web, bureau et mobile.**

## Le problème
Détenir et échanger des cryptomonnaies passe souvent par un intermédiaire centralisé.

## Ce que ça fait vraiment
Application Flutter pour web, Windows, macOS, Linux, Android et iOS.
Les écrans s'appuient sur des blocs d'état qui appellent le moteur mm2 et des services.
Des paquets locaux gèrent l'interface et la persistance.
Le README se limite à un index de guides développeur.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> V["lib/views"]
  V --> B["lib/bloc"]
  B --> MM["lib/mm2"]
  B --> SV["lib/services"]
  V --> UK["komodo_ui_kit"]
  B --> PL["komodo_persistence_layer"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à des guides séparés.

## Coût et pièges
Configuration Firebase prévue pour le développement.
Détenir de la crypto expose à des pertes ; les frais d'échange ne sont pas documentés ici.

## Ce que ce n'est pas
Pas une bibliothèque réutilisable : c'est une application complète.
Le README ne décrit ni audit de sécurité ni fonctionnement de l'échange.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : finance décentralisée et Flutter sont hors de ton périmètre data et MLOps.

