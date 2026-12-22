---
schema: 1
depot: AppHouseKitchen/AlDente-Charge-Limiter
source_readme_sha: 2311f4bee6332b0f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# AppHouseKitchen/AlDente-Charge-Limiter

> **Utilitaire macOS plafonnant la charge de la batterie, pour MacBook souvent branchés au secteur.**

## Le problème
Un MacBook maintenu en permanence à 100 % use sa batterie plus vite.
macOS ne laisse pas toujours choisir le plafond.

## Ce que ça fait vraiment
Fixe une charge maximale entre 20 et 100 % depuis la barre de menus.
Permet aussi de décharger la batterie alors que le secteur est branché.
Un outil privilégié écrit les clés SMC de la puce de charge ; la version Pro payante ajoute protection thermique et calibration.

## Comment c'est branché
```mermaid
flowchart TD
  CV["AlDente/ContentView.swift"] --> HLP["AlDente/Helper.swift"]
  HLP --> PRO["Common/HelperToolProtocol.swift"]
  PRO --> HT["HelperTool.swift"]
  HT --> SMC["SMC.swift"]
  LCH["Helper-Launchd.plist"] --> HT
```

## Essayer
Aucune commande documentée dans le README : télécharger l'application et suivre le guide d'installation du site.

## Coût et pièges
Fonctions bas niveau, à tes risques ; faire un cycle complet toutes les deux semaines pour garder la calibration.
La décharge désactive le mode capot fermé.

## Ce que ce n'est pas
Ce n'est plus un logiciel open source : le dépôt ne contient que du code ancien et des archives, la version actuelle est propriétaire.
Ne répare pas une batterie dégradée.

## Alternatives
Aucune citée dans le README.

## Pour toi
Confort matériel pour un MacBook de travail branché toute la journée, à évaluer en sachant que le code actuel n'est pas auditable.

