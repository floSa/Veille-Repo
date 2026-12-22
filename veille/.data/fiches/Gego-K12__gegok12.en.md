# Gego-K12/gegok12

> **School management software** in Laravel, with a web installer, for institutions.

## The problem
Administering a school's students, accounting and communications with scattered tools.

## What it actually does
Routes per profile (admin, accountant, API) to controllers, models and Blade views. Events trigger reminders and emails. The installer chains dependencies, key, migrations and seeders.

## How it is wired
```mermaid
flowchart TD
  IDX["public/index.php"] --> RT["routes/"]
  RT --> HTTP["app/Http"]
  HTTP --> MOD["app/Models"]
  HTTP --> EVT["app/Events"]
  EVT --> LIS["app/Listeners"]
  INST["public/installer"] --> MIG["database/migrations"]
```

## Trying it
```bash
cp .env.example .env
docker-compose up -d --build
docker exec -it school_app bash
composer install
php artisan migrate
php artisan db:seed
```

## Cost and gotchas
PHP 8.4+ and MySQL. Delete `public/installer` after use; the installer recreates the database.

## What it is not
It is not a documented LMS: the business functions are not detailed in the README.

## Alternatives
No alternative named in the README.

## For you
Skip: PHP school software with no data or AI component.
