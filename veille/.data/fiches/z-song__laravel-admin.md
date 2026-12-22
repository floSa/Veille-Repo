---
schema: 1
depot: z-song/laravel-admin
source_readme_sha: 13df793b09dfcba6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# z-song/laravel-admin

> **Générateur d'interfaces d'administration** pour applications Laravel.

## Le problème
Écrire listes, formulaires et droits d'un back-office à la main se répète dans chaque projet.

## Ce que ça fait vraiment
Construit grilles, formulaires, fiches et arbres en quelques lignes de PHP.
Gère authentification et permissions par middlewares.
Produit des pages Blade et AdminLTE.
De nombreuses extensions ajoutent éditeurs, graphiques et outils.

## Comment c'est branché
```mermaid
flowchart TD
  sp["AdminServiceProvider.php"] --> mw["Middleware/Permission.php"]
  mw --> ctl["AdminController.php"]
  ctl --> grid["Grid.php"]
  ctl --> form["Form.php"]
  grid --> view["resources/views"]
  form --> view
```

## Essayer
```bash
composer require encore/laravel-admin
php artisan vendor:publish --provider="Encore\Admin\AdminServiceProvider"
php artisan admin:install
```

## Coût et pièges
PHP 7 ou plus et Laravel 5.5 ou plus requis, avec une base de données.
Le compte par défaut est `admin` / `admin` : à changer immédiatement.

## Ce que ce n'est pas
Pas une application autonome : il faut un projet Laravel.
La compatibilité avec les Laravel récents n'est pas documentée dans le README.

## Alternatives
- SleepingOwlAdmin : une des sources d'inspiration.
- rapyd-laravel : l'autre source citée.

## Pour toi
À ignorer : écosystème PHP, sans intérêt pour une pile data en Python.

