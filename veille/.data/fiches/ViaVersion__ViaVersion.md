---
schema: 1
depot: ViaVersion/ViaVersion
source_readme_sha: 92851564dbbbaca5
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ViaVersion/ViaVersion

> **Plugin Minecraft** permettant aux clients récents de rejoindre des serveurs plus anciens.

## Le problème
Chaque nouvelle version du client Minecraft coupe l'accès aux serveurs restés sur une version antérieure.

## Ce que ça fait vraiment
Il traduit le protocole entre un client récent et un serveur plus ancien.
Le jar de base tourne sur Paper et Velocity ; des projets voisins couvrent Fabric, Forge, Bungee, Sponge ou un proxy autonome.
L'API publique, sous MIT, est séparée des protocoles sous GPL.

## Comment c'est branché
```mermaid
flowchart TD
  API["api/src"] --> COM["common/src"]
  BL["build-logic"] --> COM
  COM --> BUK["bukkit/src"]
  COM --> LEG["bukkit-legacy/src"]
  COM --> VEL["velocity/src"]
  BUK --> UNI["universal jar final"]
  VEL --> UNI
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit ; il faut un serveur Java compatible. La précision est meilleure sur Paper et via ViaFabricPlus côté client que sur les autres plateformes.

## Ce que ce n'est pas
Pas le sens inverse : un client ancien sur serveur récent relève d'autres projets Via. Ce n'est pas non plus un serveur Minecraft.

## Alternatives
Les autres projets Via* sont mentionnés sans nom de dépôt précis.

## Pour toi
Utile seulement pour administrer un serveur Minecraft ; aucun apport pour la data ou le MLOps.

