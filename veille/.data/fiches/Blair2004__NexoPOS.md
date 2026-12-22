---
schema: 1
depot: Blair2004/NexoPOS
source_readme_sha: cb136ad97c32ff3f
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Blair2004/NexoPOS

> **Point de vente web** avec stocks et comptabilité pour commerces et restaurants.

## Le problème
Ventes, stocks, clients et achats éparpillés entre outils compliquent la gestion d'un commerce.

## Ce que ça fait vraiment
Caisse, paiements, inventaire, achats, comptabilité, rôles et rapports.
Modules séparés vendus sur une place de marché, dont Oxen pour l'assistance IA avec accès MCP.

## Comment c'est branché
```mermaid
flowchart TD
  TS["resources/ts Vue"] --> RT["routes/"]
  RT --> HTTP["app/Http"]
  HTTP --> SV["app/Services"]
  SV --> MD["app/Models"]
  SV --> EV["app/Events"]
  MD --> MIG["database/migrations"]
```

## Essayer
```bash
composer install
cp .env.example .env
php artisan key:generate
npm install
npm run build
```

## Coût et pièges
PHP 8.2+, MariaDB ou MySQL, Composer, Node 24 et une file de tâches.
Plusieurs fonctions passent par des modules de la place de marché.

## Ce que ce n'est pas
Ce n'est pas un cœur tout compris : les modules ne sont pas dans ce dépôt.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est de la gestion commerciale en PHP, hors de ton champ.

