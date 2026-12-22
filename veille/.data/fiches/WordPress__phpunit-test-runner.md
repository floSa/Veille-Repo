---
schema: 1
depot: WordPress/phpunit-test-runner
source_readme_sha: 325c11df86b7ee2b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# WordPress/phpunit-test-runner

> **Lanceur des tests PHPUnit** de WordPress sur l'infrastructure d'un hébergeur, avec rapport.

## Le problème
Un hébergeur ne sait pas si sa configuration reste compatible avec WordPress sans faire tourner sa suite de tests.

## Ce que ça fait vraiment
Prépare un checkout WordPress (build Node inclus), lance PHPUnit, envoie les résultats à WordPress.org puis nettoie. La configuration passe par des variables d'environnement, en local ou via SSH. Un script `host-tools/testrunner.sh` enchaîne tout pour cron.

## Comment c'est branché
```mermaid
flowchart TD
  ENV[".env.default"] --> PREP["prepare.php"]
  TR["host-tools/testrunner.sh"] --> PREP
  PREP --> TEST["test.php"]
  TEST --> REP["report.php"]
  REP --> CLEAN["cleanup.php"]
  COMPOSE["compose.yaml"] --> ENTRY["docker/entrypoint.sh"]
  ENTRY --> PREP
```

## Essayer
```bash
cp .env.default .env
source .env
php prepare.php
php test.php
php report.php
php cleanup.php
```

## Coût et pièges
Il faut PHP 7.4+, MySQL ou MariaDB, Composer, Node 24 et une base jetable : elle est détruite entre les tests. Les options SSH par défaut désactivent la vérification de la clé d'hôte.

## Ce que ce n'est pas
Ce n'est pas un testeur de thèmes ou d'extensions : il exécute la suite du cœur de WordPress. Publier les résultats demande un compte bot.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : l'outil s'adresse aux hébergeurs WordPress, sans rapport avec un travail data ou MLOps.

