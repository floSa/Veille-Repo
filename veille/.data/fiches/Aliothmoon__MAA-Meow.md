---
schema: 1
depot: Aliothmoon/MAA-Meow
source_readme_sha: 91ca2ccbc005b730
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, télémétrie]
verdict: ignorer
---

# Aliothmoon/MAA-Meow

> **Portage** Android de MAA, qui automatise les tâches quotidiennes du jeu Arknights.

## Le problème
MAA demandait un PC ou un émulateur pour automatiser le jeu.

## Ce que ça fait vraiment
Exécute MAA Core sur le téléphone, reconnaît l'écran et agit, en fenêtre flottante ou sur écran virtuel en arrière-plan, avec tâches planifiées et mises à jour automatiques.

## Comment c'est branché
```mermaid
flowchart TD
  SC["setup_maa_core.py"] --> APP["app/src"]
  BL["build-logic"] --> APP
  ANN["annotation-api"] --> KSP["ksp-processor"]
  KSP --> APP
  HID["hidden-api"] --> APP
  APP --> SH["Shizuku ou root"]
```

## Essayer
Aucune commande d'utilisation documentée : télécharger la dernière version, Android 9 ou plus.

## Coût et pièges
Shizuku ou root requis. Fonctions instables, télémétrie anonyme désactivable, et l'automatisation d'un jeu peut enfreindre ses conditions.

## Ce que ce n'est pas
Pas un produit officiel du jeu ni un outil d'automatisation généraliste.

## Alternatives
MaaAssistantArknights : le projet d'origine, sur PC.

## Pour toi
À ignorer : bot de jeu, intéressant au plus comme exemple de reconnaissance d'image appliquée.

