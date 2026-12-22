---
schema: 1
depot: LoopKit/LoopKit
source_readme_sha: 337ce47f351fa921
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# LoopKit/LoopKit

> **Briques iOS** pour construire sa propre application de délivrance d'insuline en boucle fermée.

## Le problème
Développer une application de boucle fermée impose de réécrire stockage, calculs d'insuline active et écrans de saisie.

## Ce que ça fait vraiment
Il fournit le stockage via HealthKit et Core Data, des types de données, des calculs comme l'insuline active et des écrans de base. MockKit simule des appareils pour les tests et l'application d'exemple.

## Comment c'est branché
```mermaid
flowchart TD
  dev["DeviceManager"] --> ins["InsulinKit"]
  dev --> glu["GlucoseKit"]
  carb["CarbKit"] --> ins
  ins --> ui["LoopKitUI"]
  mock["MockKit"] --> dev
  tests["LoopKitTests"] --> ins
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Développement iOS requis. C'est un domaine médical à risque : une erreur peut mettre une personne en danger.

## Ce que ce n'est pas
Il ne prend aucune décision de traitement et ne communique pas avec les pompes : ces bibliothèques sont maintenues à part.

## Alternatives
Loop : l'application complète construite sur LoopKit.

## Pour toi
À ignorer hors santé connectée : briques Swift spécialisées, sans apprentissage automatique documenté.

