# 4jean/lav_sms

> **School management** in Laravel 8 for primary and middle schools, with seven account types.

## The problem
Grades, payments, timetables and the library are often tracked separately.
Parents and pupils have no direct access to them.

## What it actually does
It manages classes, subjects, exams, grading scales and school fees.
It prints report cards and receipts, and gives each role its own screens.
Part of it (calendar, librarian and accountant pages) is still under construction.

## How it is wired
```mermaid
flowchart TD
  PUB["public/index.php"] --> RT["routes/"]
  RT --> HTTP["app/Http"]
  HTTP --> REPO["app/Repositories"]
  REPO --> MOD["app/Models"]
  MOD --> MIG["database/migrations"]
  HTTP --> VIEW["resources/views"]
```

## Trying it
```bash
composer install
php artisan migrate
php artisan db:seed
```

## Cost and gotchas
Free, but you need PHP, composer and a database. Seeded accounts have the password `cj`: change them. Laravel 8 is old.

## What it is not
Not a finished or recently maintained product.
Not ready to host pupil data without a security review.

## Alternatives
None cited in the README.

## For you
Skip it, as it is an old PHP application with no data or AI component.
