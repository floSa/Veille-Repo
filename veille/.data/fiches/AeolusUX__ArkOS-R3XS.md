---
schema: 1
depot: AeolusUX/ArkOS-R3XS
source_readme_sha: a908a01e2b78d3f5
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, archivé, mainteneur unique]
verdict: ignorer
---

# AeolusUX/ArkOS-R3XS

> **Page d'archive** des images ArkOS pour consoles portables de la famille R3XS.

## Le problème
Ces consoles ont des écrans différents et exigent l'image et la configuration d'écran adaptées.

## Ce que ça fait vraiment
Le README pointe vers des images ArkOS 2.0 hébergées ailleurs.
Il explique le mode de choix d'écran au démarrage par combinaisons de boutons.
Des pages HTML identifient l'écran à partir du fichier dtb ; des fichiers texte gardent les anciennes versions.

## Comment c'est branché
```mermaid
flowchart TD
  C["_config.yml"] --> L["_layouts/default.html"]
  L --> R["README.md"]
  R --> D["tools/dtbIdentify.htm"]
  D --> E["tools/dtbdataextract.html"]
  R --> A["tools/v0.txt à v4_3.txt"]
```

## Essayer
Aucune commande documentée : télécharger l'image et la flasher sur carte SD.

## Coût et pièges
Gratuit. Ne pas changer d'écran au premier démarrage, qui dure jusqu'à dix minutes. Liens externes dont la pérennité n'est pas garantie.

## Ce que ce n'est pas
Pas le code source du système : des liens et de la documentation. Dépôt archivé, sans licence.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : rétro-jeu sur console portable, sans rapport avec ton métier.

