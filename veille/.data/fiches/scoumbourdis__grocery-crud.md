---
schema: 1
depot: scoumbourdis/grocery-crud
source_readme_sha: 49e9a5b0ed4cb321
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# scoumbourdis/grocery-crud

> **Bibliothèque** PHP pour CodeIgniter qui génère des écrans CRUD, pour développeurs web.

## Le problème
Écrire à la main listes, formulaires et suppressions pour chaque table est répétitif.

## Ce que ça fait vraiment
Un contrôleur configure `Grocery_CRUD`, qui interroge la base par son modèle.
Les images sont traitées par `image_moo` et le rendu part dans une vue.
Le README annonce un CRUD sans personnaliser JavaScript ni CSS.

## Comment c'est branché
```mermaid
flowchart TD
  EX["controllers/Examples.php"] --> GC["Grocery_CRUD.php"]
  GC --> CFG["config/grocery_crud.php"]
  GC --> GM["Grocery_crud_model.php"]
  GC --> IM["image_moo.php"]
  GC --> VIEW["views/example.php"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, PHP et CodeIgniter requis. Dernier push en 2021, 234 issues ouvertes.

## Ce que ce n'est pas
Pas un framework complet ni une application autonome.
La licence GPL-3.0 pèse sur une redistribution de produit.

## Alternatives
Non documenté.

## Pour toi
À ignorer : PHP hors de ta pile et projet sans activité récente, sans apport pour de la data.

