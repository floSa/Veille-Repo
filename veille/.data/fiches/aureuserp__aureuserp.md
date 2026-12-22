---
schema: 1
depot: aureuserp/aureuserp
source_readme_sha: 18919d6badf341f8
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# aureuserp/aureuserp

> **ERP modulaire** sur Laravel et Filament pour PME : comptabilité, stocks, RH, projets.

## Le problème
Gérer comptabilité, stocks et RH dans des outils séparés disperse les données d'une entreprise.

## Ce que ça fait vraiment
Fournit des panneaux d'administration et client, avec rôles et permissions via Filament Shield.
Les modules (ventes, achats, fabrication, recrutement, etc.) s'installent à la carte par commande Artisan.
Une API, vue sur les catégories de stockage, valide, autorise et persiste via Eloquent.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> ADM["AdminPanelProvider.php"]
  ADM --> UI["StorageCategoryResource.php"]
  API["StorageCategoryController.php"] --> REQ["StorageCategoryRequest.php"]
  API --> POL["StorageCategoryPolicy.php"]
  API --> MOD["StorageCategory.php"]
  MOD --> DB["Base de données"]
```

## Essayer
```bash
git clone https://github.com/aureuserp/aureuserp.git
composer install
php artisan erp:install
php artisan serve
```

## Coût et pièges
PHP 8.3+, Composer, MySQL, MariaDB ou PostgreSQL. Désinstaller un module supprime ses tables et données.
Une offre d'hébergement géré est proposée par l'éditeur.

## Ce que ce n'est pas
Pas un produit clé en main sans administration.
La mention « éprouvé en production » du README n'est étayée par aucun chiffre.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car un ERP en PHP ne sert pas un travail data, IA ou MLOps.

