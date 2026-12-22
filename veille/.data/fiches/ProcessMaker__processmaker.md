---
schema: 1
depot: ProcessMaker/processmaker
source_readme_sha: f0b61962ec9ef3d2
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# ProcessMaker/processmaker

> **Suite de gestion de processus métier avec formulaires, rôles et routage, pour entreprises.**

## Le problème
Les validations et circuits métier passent par mails et tableurs, sans traçabilité.
Les coder un à un coûte cher.

## Ce que ça fait vraiment
Application Laravel avec interface Vue pour modéliser des processus BPMN, concevoir des écrans et assigner des tâches.
Jobs et événements exécutent les processus ; une API documentée en OpenAPI 3.0 les pilote.
Des métriques Prometheus et Grafana et un mode multi-locataire sont prévus.

## Comment c'est branché
```mermaid
flowchart TD
  JS["resources/js - Vue"] --> ROUTES["routes/api.php"]
  ROUTES --> HTTP["ProcessMaker/Http"]
  HTTP --> MODELS["ProcessMaker/Models"]
  HTTP --> BPMN["BpmnEngine.php"]
  BPMN --> JOBS["Jobs et Events"]
  MODELS --> MIG["database/migrations"]
```

## Essayer
Le README recommande la version Docker (pm4core-docker). En installation manuelle :
```bash
composer install
php artisan processmaker:install
npm install
npm run dev
```

## Coût et pièges
Pile lourde : PHP 8.1, MySQL 8, Redis, Nginx, Docker, Node.
Une offre entreprise existe, avec des paquets privés.

## Ce que ce n'est pas
Pas un orchestrateur de pipelines de données ou de ML.
Les identifiants par défaut `admin`/`admin` du README ne conviennent qu'au développement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : il orchestre des tâches humaines, pas des pipelines de données.

