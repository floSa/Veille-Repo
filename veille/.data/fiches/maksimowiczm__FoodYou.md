---
schema: 1
depot: maksimowiczm/FoodYou
source_readme_sha: 81a7198306db2bdd
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# maksimowiczm/FoodYou

> **Journal alimentaire** Android local, pour suivre sa nutrition sans créer de compte.

## Le problème
Les applications de nutrition exigent souvent un compte et envoient les repas sur leurs serveurs.

## Ce que ça fait vraiment
Suit calories, macros, vitamines et minéraux avec objectifs personnalisés.
Interroge Open Food Facts, USDA FoodData Central et la base suisse de composition des aliments.
Permet de créer des recettes et de scanner des codes-barres. Données stockées sur l'appareil.

## Comment c'est branché
```mermaid
flowchart TD
  B["settings.gradle.kts"] --> A["app/src"]
  A --> R["shared/resources"]
  A --> S["shared/barcodescanner"]
  A --> DB["app/schemas Room"]
  T["dev scripts de traduction"] --> R
  M["metadata"] --> A
```

## Essayer
Aucune commande dans le README. Installation par les magasins d'applications, dont F-Droid, avec empreinte de signature publiée.

## Coût et pièges
Gratuit. Sans compte, la sauvegarde des données est à ta charge. Une centaine d'issues ouvertes.

## Ce que ce n'est pas
Pas un conseil médical ni un service synchronisé entre appareils. Android seulement.

## Alternatives
- OpenNutriTracker : autre suivi nutritionnel libre.
- Waistline : autre journal alimentaire libre.
- Energize : cité comme application similaire.

## Pour toi
Ignorer : usage personnel, sans brique data ou IA à réutiliser au travail.

