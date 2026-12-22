---
schema: 1
depot: gusmanb/logicanalyzer
source_readme_sha: 4884869bb233bbec
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# gusmanb/logicanalyzer

> **Analyseur logique** bon marché à base de Raspberry Pi Pico, avec logiciel de bureau.

## Le problème
Les analyseurs logiques du commerce coûtent cher pour déboguer des signaux numériques amateurs.

## Ce que ça fait vraiment
Le firmware sur Pico ou Pico 2 échantillonne 24 canaux, chaînables jusqu'à 120.
Le logiciel affiche les captures, avec mode rafale et connexion Wi-Fi sur Pico W.
Les décodeurs de protocoles sigrok sont pris en charge.
Les fichiers de la carte et du boîtier sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  PCB["Electronics PCB"] --> FW["Firmware Pico"]
  PCB --> FW2["Firmware Pico2"]
  BOI["Enclosure"] --> PCB
  FW --> APP["Software/LogicAnalyzer"]
  FW2 --> APP
  DEC["Software/decoders sigrok"] --> APP
```

## Essayer
Aucune commande d'installation documentée : télécharger les fichiers compilés dans les versions publiées.

## Coût et pièges
Il faut fabriquer ou commander la carte et avoir un Pico. Les commandes directes ne sont pas toujours acceptées. L'auteur reconnaît une documentation un peu dépassée et de longues pauses.

## Ce que ce n'est pas
Ce n'est pas un oscilloscope : seuls les niveaux logiques sont lus. Ce n'est pas un produit avec support garanti.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil d'électronique, utile seulement si tu débogues des capteurs sur un projet embarqué.

