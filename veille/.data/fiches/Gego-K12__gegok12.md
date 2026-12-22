---
schema: 1
depot: Gego-K12/gegok12
source_readme_sha: 4d4cfa732c0ca916
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# Gego-K12/gegok12

> **Logiciel de gestion scolaire** en Laravel, avec installateur web, pour établissements.

## Le problème
Administrer élèves, comptabilité et communications d'une école avec des outils dispersés.

## Ce que ça fait vraiment
Routes par profil (admin, comptable, API) vers des contrôleurs, modèles et vues Blade. Les événements déclenchent rappels et mails. L'installateur enchaîne dépendances, clé, migrations et seeders.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["public/index.php"] --> RT["routes/"]
  RT --> HTTP["app/Http"]
  HTTP --> MOD["app/Models"]
  HTTP --> EVT["app/Events"]
  EVT --> LIS["app/Listeners"]
  INST["public/installer"] --> MIG["database/migrations"]
```

## Essayer
```bash
cp .env.example .env
docker-compose up -d --build
docker exec -it school_app bash
composer install
php artisan migrate
php artisan db:seed
```

## Coût et pièges
PHP 8.4+ et MySQL. Supprimer `public/installer` après usage ; l'installateur recrée la base.

## Ce que ce n'est pas
Ce n'est pas un LMS documenté : les fonctions métier ne sont pas détaillées dans le README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : progiciel scolaire PHP sans composant data ou IA.

