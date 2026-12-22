---
schema: 1
depot: exekx/FS25_RealisticHarvesting
source_readme_sha: 55e1e433ebf5ba83
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# exekx/FS25_RealisticHarvesting

> **Mod Farming Simulator 25** qui simule la charge physique et les pertes de grain des moissonneuses.

## Le problème
Dans le jeu de base, une moissonneuse avance à pleine vitesse sans effort ni perte.

## Ce que ça fait vraiment
Calcule la puissance demandée (frottements, coupe, battage, pente) et freine l'engin en surcharge.
Ajoute pertes de grain, humidité, adventices, usure et réglages par culture.
Fournit un affichage en cabine, un terminal d'historique et quatre niveaux d'électronique.
Le multijoueur est synchronisé par des événements réseau.

## Comment c'est branché
```mermaid
flowchart TD
MD["modDesc.xml"] --> MN["src/main.lua"]
MN --> MGR["RHM_RealisticHarvestManager.lua"]
MGR --> CMB["rhm_Combine.lua"]
MGR --> CUT["rhm_Cutter.lua"]
MGR --> SET["src/settings"]
GUI["src/gui"] --> SET
NET["src/network"] --> CMB
```

## Essayer
Aucune commande documentée : copier `FS25_RealisticHarvesting.zip` dans le dossier `mods`, puis l'activer.

## Coût et pièges
Il faut le jeu Farming Simulator 25.
GPL-3.0 pour toute réutilisation du code.

## Ce que ce n'est pas
Pas un outil agronomique : les valeurs servent au jeu.
La référence ASABE est revendiquée, non démontrée dans le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un mod de jeu, même si le modèle de puissance est une lecture curieuse.

