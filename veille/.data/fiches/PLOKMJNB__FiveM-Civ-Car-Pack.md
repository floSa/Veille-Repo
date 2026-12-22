---
schema: 1
depot: PLOKMJNB/FiveM-Civ-Car-Pack
source_readme_sha: 1192436117078739
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# PLOKMJNB/FiveM-Civ-Car-Pack

> **Pack de voitures civiles à installer sur un serveur FiveM, pour ses administrateurs.**

## Le problème
Ajouter des dizaines de véhicules un par un à un serveur de jeu demande de chercher, convertir et déclarer chaque modèle.

## Ce que ça fait vraiment
Regroupe des modèles de voitures créés par divers auteurs, avec leur code d'apparition et un lien vers l'original. `fxmanifest.lua` déclare les modèles et les données ; des fichiers annexes les branchent sur vMenu, une base SQL ou un spawner.

## Comment c'est branché
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> STREAM["stream/"]
  FX --> DATA["data/"]
  FX --> SRV["server.lua"]
  NAMES["vehicle_names.lua"] --> SRV
  DATA --> VMENU["example_vmenu_addons.json"]
  SH["shared.lua"] --> SQL["vehicle.sql"]
```

## Essayer
Aucune commande documentée : le README renvoie à une page wiki pour l'installation.

## Coût et pièges
Gratuit. Il faut un serveur FiveM, et mettre à jour `addons.json` de vMenu avec tous les noms. Les droits sur les modèles tiers ne sont pas précisés.

## Ce que ce n'est pas
Ce ne sont pas des créations du mainteneur. Ce n'est pas un logiciel, et sans licence la redistribution reste floue.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car ce sont des ressources de jeu sans licence, sans push depuis 2024 et sans apport pour la data.

