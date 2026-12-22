# z-song/laravel-admin

> **Admin interface generator** for Laravel applications.

## The problem
Hand-writing the lists, forms and permissions of a back office is repeated in every project.

## What it actually does
Builds grids, forms, detail views and trees in a few lines of PHP.
Handles authentication and permissions through middleware.
Produces Blade and AdminLTE pages.
Many extensions add editors, charts and tools.

## How it is wired
```mermaid
flowchart TD
  sp["AdminServiceProvider.php"] --> mw["Middleware/Permission.php"]
  mw --> ctl["AdminController.php"]
  ctl --> grid["Grid.php"]
  ctl --> form["Form.php"]
  grid --> view["resources/views"]
  form --> view
```

## Trying it
```bash
composer require encore/laravel-admin
php artisan vendor:publish --provider="Encore\Admin\AdminServiceProvider"
php artisan admin:install
```

## Cost and gotchas
PHP 7 or later and Laravel 5.5 or later required, with a database.
The default account is `admin` / `admin`: change it immediately.

## What it is not
Not a standalone application: you need a Laravel project.
Compatibility with recent Laravel versions is not documented in the README.

## Alternatives
- SleepingOwlAdmin: one of the sources of inspiration.
- rapyd-laravel: the other source cited.

## For you
Skip it: PHP ecosystem, of no interest for a Python data stack.
