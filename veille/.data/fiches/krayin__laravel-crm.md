---
schema: 1
depot: krayin/laravel-crm
source_readme_sha: 2927ae3518697292
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# krayin/laravel-crm

> **CRM open source** en Laravel et Vue.js pour PME qui gèrent leurs prospects.

## Le problème
Suivre prospects, contacts et pipelines dans des tableurs fait perdre des informations.

## Ce que ça fait vraiment
Administration de pipelines et d'étapes de vente, contacts, produits, devis, activités et campagnes.
Tableau de bord, attributs personnalisés, analyse d'e-mails via Sendgrid.
Architecture modulaire sous `packages/Webkul`, avec import de données.

## Comment c'est branché
```mermaid
flowchart TD
  A["administrateur"] --> C["PipelineController.php"]
  C --> F["PipelineForm.php"]
  C --> R["PipelineRepository.php"]
  R --> M["Pipeline.php"]
  R --> D["config/database.php"]
  I["DataTransfer Importers"] --> D
```

## Essayer
```bash
composer create-project
php artisan krayin-crm:install
php artisan serve
```
La première commande est reprise telle quelle du README, sans nom de paquet.

## Coût et pièges
PHP 8.3, Composer 2.5, MySQL 8 ou MariaDB 11.4, 3 Go de RAM, Apache ou NGINX.
Identifiants admin par défaut (`admin@example.com` / `admin123`) à changer. Hébergement cloud et extensions proposés à part.

## Ce que ce n'est pas
Pas un service clé en main sans serveur : l'installation est manuelle.
La version SaaS multi-locataire et les extensions WhatsApp et VoIP sont des offres séparées.

## Alternatives
non documenté

## Pour toi
À ignorer : application métier PHP sans rapport avec la data ou le MLOps, sauf comme source de données CRM.

