---
schema: 1
depot: WordPress/wordcamp.org
source_readme_sha: effe355edcb31217
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: ignorer
---

# WordPress/wordcamp.org

> **Plateforme WordPress multisite** qui gère les conférences WordCamp et les meetups WordPress.

## Le problème
Chaque WordCamp a besoin d'un site et d'outils de logistique.
Une plateforme commune évite de les recréer à chaque édition.

## Ce que ça fait vraiment
Héberge thèmes et plugins dans `public_html/wp-content`.
Route événements et groupes par des fichiers sunrise.
Lance PHP-FPM et MariaDB amorcée par un SQL de développement.
Contrôle la qualité avec PHPUnit, Playwright et des hooks Git.

## Comment c'est branché
```mermaid
flowchart TD
  DC["docker-compose.yaml"] --> DF["Dockerfile.php-fpm"]
  DC --> DM["Dockerfile.mariadb"]
  DM --> DB["wordcamp_dev.sql"]
  DF --> PH["public_html/wp-content"]
  SUN["sunrise-events.php"] --> PH
  E2E["tests/e2e"] --> PH
```

## Essayer
Aucune commande documentée dans le README : il renvoie vers un guide de mise en place Docker.

## Coût et pièges
Docker nécessaire pour l'environnement local. Failles à signaler via HackerOne.
Aucune licence déclarée au catalogue.

## Ce que ce n'est pas
Pas un produit générique de gestion d'événements à installer chez soi.
C'est le code de la plateforme de la communauté WordPress.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : code PHP très spécifique à une communauté, sans apport pour la data ou le MLOps.

