# ProcessMaker/processmaker

> **Business process management suite with forms, roles and routing, for companies.**

## The problem
Approvals and business workflows go through emails and spreadsheets, with no traceability.
Coding them one by one is expensive.

## What it actually does
A Laravel application with a Vue interface to model BPMN processes, design screens and assign tasks.
Jobs and events execute the processes; an API documented in OpenAPI 3.0 drives them.
Prometheus and Grafana metrics and a multi-tenant mode are provided.

## How it is wired
```mermaid
flowchart TD
  JS["resources/js - Vue"] --> ROUTES["routes/api.php"]
  ROUTES --> HTTP["ProcessMaker/Http"]
  HTTP --> MODELS["ProcessMaker/Models"]
  HTTP --> BPMN["BpmnEngine.php"]
  BPMN --> JOBS["Jobs et Events"]
  MODELS --> MIG["database/migrations"]
```

## Trying it
The README recommends the Docker version (pm4core-docker). For a manual installation:
```bash
composer install
php artisan processmaker:install
npm install
npm run dev
```

## Cost and gotchas
A heavy stack: PHP 8.1, MySQL 8, Redis, Nginx, Docker, Node.
An enterprise offering exists, with private packages.

## What it is not
Not an orchestrator for data or ML pipelines.
The README's default credentials `admin`/`admin` are suitable only for development.

## Alternatives
None named in the README.

## For you
Skip: it orchestrates human tasks, not data pipelines.
