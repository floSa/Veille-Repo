---
schema: 1
depot: unkyulee/micro-journal
source_readme_sha: d753a5e4f76af23a
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# unkyulee/micro-journal

> Projet à fabriquer soi-même : une machine à écrire numérique sans distraction.

## Le problème
Écrire sur un ordinateur expose aux notifications et aux onglets. L'auteur veut un appareil qui ne sert qu'à écrire.

## Ce que ça fait vraiment
Le dépôt documente plusieurs révisions matérielles (Raspberry Pi, ESP32, téléphone, écran e-ink) avec fichiers STL, guides de montage et micrologiciels de clavier QMK Vial. Un dossier commun regroupe cartes clavier et synchronisation Google Drive.

## Comment c'est branché
```mermaid
flowchart TD
  R["readme.md"] --> R6["rev.6/6.0"]
  R --> R2["rev.2/2.1"]
  R --> R8["rev.8/8.0/build.md"]
  R6 --> K7["rev.7 keyboard.json"]
  S["shared/readme.md"] --> K48["shared/keyboard-48"]
  S --> SYNC["GoogleDriveSync/sync.js"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Fichiers gratuits, mais composants, impression 3D et soudure à ta charge ; des montages sur commande sont vendus. La licence est à lire avant réutilisation.

## Ce que ce n'est pas
Ce n'est pas un produit fini ni un logiciel d'écriture à installer. Les révisions sont des expérimentations distinctes, pas des versions successives.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour le travail data ; intéressant seulement comme loisir d'électronique.

