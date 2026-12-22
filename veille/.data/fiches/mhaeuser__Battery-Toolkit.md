---
schema: 1
depot: mhaeuser/Battery-Toolkit
source_readme_sha: 0f46519fb9426eb0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# mhaeuser/Battery-Toolkit

> **Utilitaire macOS** limitant la charge de la batterie, pour Mac Apple Silicon.

## Le problème
Garder une batterie toujours à 100 % l'use plus vite, et le réglage d'Apple ne se paramètre pas.

## Ce que ça fait vraiment
Fixe une limite haute (au moins 50 %) et basse (au moins 20 %) de charge.
Permet de couper l'adaptateur sans le débrancher et d'ordonner charge ou arrêt depuis la barre des menus.
Un démon privilégié pilote le contrôleur SMC et authentifie les commandes.

## Comment c'est branché
```mermaid
flowchart TD
  ad["BTAppDelegate.swift"] --> ac["BTActions.swift"]
  ac --> dx["BTDaemonXPCClient.swift"]
  dx --> xs["BTDaemonXPCServer.swift"]
  xs --> bd["BTDaemon.swift"]
  bd --> ps["BTPowerState.swift"]
  ps --> smc["SMCComm.swift"]
```

## Essayer
```bash
brew tap mhaeuser/mhaeuser
brew install battery-toolkit
```

## Coût et pièges
Gratuit, BSD-3-Clause. Non notarisé par Apple : il faut autoriser l'ouverture manuellement.
Désactiver la charge optimisée de macOS ; la limite ne tient pas Mac éteint ou au redémarrage.

## Ce que ce n'est pas
Pas compatible Intel. Dépôt archivé : aucune correction à attendre face aux évolutions de macOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : dépôt archivé avec un démon privilégié, un risque inutile sur un poste de travail.

