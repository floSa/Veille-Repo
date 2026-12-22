---
schema: 1
depot: ZhooL/FS25_EnhancedVehicle
source_readme_sha: 293b604cc7551704
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, licence à clauses commerciales, mainteneur unique, archivé]
verdict: ignorer
---

# ZhooL/FS25_EnhancedVehicle

> **Mod Farming Simulator 25 ajoutant guidage de voie, différentiels et HUD enrichi.**

## Le problème
Le jeu de base ne propose ni guidage précis de voie ni contrôle fin de la transmission.

## Ce que ça fait vraiment
Verrouille le cap ou la voie et calcule les lignes selon la largeur de travail.
Ajoute frein de stationnement, blocage de différentiels et bascule deux ou quatre roues motrices.
Affiche dégâts, carburant, régime, masse et kilométrage.

## Comment c'est branché
```mermaid
flowchart TD
  D1["modDesc.xml"] --> D2["Loader.lua"]
  D2 --> L1["FS25_EnhancedVehicle.lua"]
  L1 --> L3["libConfig.lua"]
  L1 --> L2["Event.lua"]
  L1 --> U1["ui HUD.lua"]
  L1 --> U2["ui UI.lua"]
```

## Essayer
Aucune commande documentée. Télécharger `FS25_EnhancedVehicle.zip` depuis le dépôt ou le site de l'auteur.

## Coût et pièges
Développement arrêté et dépôt archivé ; pas de consoles.
Le README annonce CC BY-NC-SA 4.0 et interdit la monétisation, mais GitHub ne détecte aucune licence.

## Ce que ce n'est pas
Pas un mod maintenu : aucune correction à attendre.
En multijoueur, consommation et température sont fausses hors de l'hôte.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : mod de jeu abandonné, sans intérêt technique pour la donnée ou l'IA.

