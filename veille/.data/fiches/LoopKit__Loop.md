---
schema: 1
depot: LoopKit/Loop
source_readme_sha: 56800501bba98c1f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# LoopKit/Loop

> **Modèle d'application iOS** pour construire soi-même un système d'administration automatique d'insuline.

## Le problème
La gestion du diabète demande des ajustements de dose permanents à partir de la glycémie.

## Ce que ça fait vraiment
L'app calcule les doses dans `Loop/Managers` à partir des données de glycémie, au-dessus des frameworks LoopKit (stockage et calculs).
Des extensions couvrent Apple Watch, widget, Siri et statut.

## Comment c'est branché
```mermaid
flowchart TD
  LC["LoopCore"] --> LOOP["Loop/Managers : dosage"]
  COM["Common"] --> LOOP
  VIEW["Loop/Views"] --> LOOP
  LOOP --> WID["Loop Widget Extension"]
  LOOP --> INT["Intent Extension Siri"]
  COM --> WA["WatchApp Extension"]
```

## Essayer
Aucune commande documentée dans le README ; l'installation est renvoyée vers les Loop Docs.

## Coût et pièges
Le projet se déclare très expérimental et non approuvé pour un traitement.
La licence n'est pas identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas un dispositif médical homologué ni une application prête à installer.
Une erreur de configuration peut mettre la santé en danger.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer hors besoin médical personnel, car il s'agit d'un domaine à risque vital ; un algorithme de dosage ne se réutilise pas en data science sans expertise clinique.

