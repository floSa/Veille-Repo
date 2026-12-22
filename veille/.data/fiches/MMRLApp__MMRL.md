---
schema: 1
depot: MMRLApp/MMRL
source_readme_sha: 59dd0802b6b30cfa
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# MMRLApp/MMRL

> **Gestionnaire Android de modules Magisk**, pour les utilisateurs d'appareils déjà rootés.

## Le problème
Installer et suivre des modules depuis plusieurs dépôts à la main est pénible.

## Ce que ça fait vraiment
Gère les modules de dépôts communautaires avec Magisk, KernelSU et APatch.
Installe en lot et résout les dépendances.
Affiche le contenu des fichiers des modules, une liste noire et des statistiques.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> UI["ui/src"]
  APP --> DS["datastore/src"]
  APP --> PLAT["platform/src"]
  PLAT --> HID["hidden-api/src"]
  PLAT --> COMPAT["compat/src"]
  DOC["docs REPO-JSON"] --> APP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Requiert un appareil rooté. Les modules tiers ont des droits élevés : lire leur contenu avant installation.

## Ce que ce n'est pas
Ne roote pas l'appareil.
Le README ne garantit pas la sûreté des modules distribués par les dépôts.

## Alternatives
MRepoApp/MRepo : cité dans les crédits, gestionnaire de dépôts proche.

## Pour toi
À ignorer : administration d'un téléphone rooté, hors du champ data et IA.

