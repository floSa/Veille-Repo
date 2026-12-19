---
schema: 1
depot: arduino/arduino-ide
source_readme_sha: 4a9e7fc1e00b9303
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# arduino/arduino-ide

> Environnement de développement Arduino 2.x, pour programmer et téléverser vers des cartes Arduino.

## Le problème
Écrire, compiler et téléverser du code sur des cartes Arduino demande un éditeur adapté.

## Ce que ça fait vraiment
Réécriture complète de l'IDE 1.x, basée sur le framework Theia et Electron. Compilation et téléversement sont confiés à une instance d'`arduino-cli` en mode démon. L'interface reprend celle de la version 1.x pour faciliter la migration.

## Comment c'est branché
```mermaid
flowchart LR
  U["Développeur"] --> I["Arduino IDE 2.x"]
  I --> T["Theia + Electron"]
  I --> C["arduino-cli en démon"]
  C --> K["Compilation"]
  C --> V["Téléversement vers la carte"]
```

## Essayer
Aucune commande : télécharger la version depuis la page de téléchargement du site Arduino.

## Coût et pièges
Gratuit. Licence AGPL-3.0. 650 issues ouvertes. Téléchargement depuis le site Arduino et non depuis GitHub.

## Ce que ce n'est pas
Pas un partage de code avec l'IDE 1.x. Pas un outil de machine learning embarqué : c'est un éditeur et une chaîne de téléversement.

## Alternatives
Aucune alternative nommée dans le README (l'ancien IDE 1.x a son propre dépôt).

## Pour toi
À ignorer : utile seulement pour programmer des cartes Arduino, sans lien direct avec un travail data / IA / MLOps.

