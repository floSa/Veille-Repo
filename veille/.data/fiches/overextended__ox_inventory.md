---
schema: 1
depot: overextended/ox_inventory
source_readme_sha: 20eb5b2c556cc317
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# overextended/ox_inventory

> Système d'inventaire à emplacements pour serveurs de jeu de rôle FiveM.

## Le problème
Les serveurs de jeu de rôle ont besoin de gérer objets, armes, boutiques et coffres sans triche côté client.

## Ce que ça fait vraiment
Stocke des objets par emplacement avec métadonnées et durabilité, et remplace le système d'armes par défaut.
Gère boutiques, coffres, artisanat et coffres de véhicules, avec validation côté serveur et journalisation.
L'interface est une application React.

## Comment c'est branché
```mermaid
flowchart TD
  FM["FiveM"] --> EV["useNuiEvent.ts"]
  EV --> APP["App.tsx"]
  APP --> ST["store/inventory.ts"]
  APP --> UI["components/inventory"]
  UI --> RQ["fetchNui.ts"]
  RQ --> SRV["Serveur d'inventaire"]
```

## Essayer
Aucune commande documentée : télécharger l'archive `ox_inventory.zip` de la dernière version.

## Coût et pièges
Il faut un serveur FiveM. Les contributions sont soumises à un accord de licence (CLA).

## Ce que ce n'est pas
Ce n'est pas un inventaire réutilisable hors FiveM.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : module de jeu, sans usage en data ou IA.

