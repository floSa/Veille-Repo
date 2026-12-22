---
schema: 1
depot: activeadmin/activeadmin
source_readme_sha: e3732380250ea526
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# activeadmin/activeadmin

> **Framework Ruby on Rails** pour générer des interfaces d'administration avec un DSL.

## Le problème
Chaque application Rails a besoin d'un back-office.
L'écrire page par page est répétitif.

## Ce que ça fait vraiment
On déclare des ressources dans un DSL ; il produit contrôleurs, vues, filtres et actions groupées.
S'appuie sur Devise, Ransack, Kaminari, Formtastic, Arbre et Tailwind.
Des générateurs l'intègrent dans un projet Rails existant.

## Comment c'est branché
```mermaid
flowchart TD
  DSL["lib/active_admin.rb"] --> C["app/controllers/active_admin"]
  G["lib/generators/active_admin"] --> C
  C --> V["app/views/active_admin"]
  V --> JS["app/javascript/active_admin"]
  DSL --> H["lib/active_admin/helpers"]
  DSL --> A["authorization_adapter.rb"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie à la documentation.

## Coût et pièges
Besoin réel : Ruby et une application Rails.
Offre entreprise via l'abonnement Tidelift.

## Ce que ce n'est pas
Pas un outil d'administration autonome ni un outil de tableaux de bord analytiques.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : utile seulement dans un projet Rails, loin d'une pile Python data.

