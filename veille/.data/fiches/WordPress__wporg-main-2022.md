---
schema: 1
depot: WordPress/wporg-main-2022
source_readme_sha: 9b719893ca8021e2
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: ignorer
---

# WordPress/wporg-main-2022

> **Thème de blocs** du site WordPress.org, avec son environnement de développement local.

## Le problème
Les pages du site doivent être versionnées tout en restant éditables dans l'éditeur.

## Ce que ça fait vraiment
Thème enfant fait de templates HTML, patterns PHP et blocs personnalisés.
Une action horaire convertit les pages publiées en patterns et ouvre une pull request.
Environnement par wp-env (Docker) ou WordPress Playground.

## Comment c'est branché
```mermaid
flowchart TD
F["functions.php"] --> INC["inc"]
TH["theme.json"] --> T["templates"]
T --> P["patterns"]
EX["export-content/index.php"] --> P
ENV[".wp-env.json"] --> SET["env/setup.sh"]
SET --> F
```

## Essayer
```bash
npm install
composer install
npm run setup:tools
npx wp-env start
npm run setup:wp
```

## Coût et pièges
Docker, Composer et SVN ; `npx wp-env clean all` efface le contenu local.
Fusionner une PR ne déploie rien : un script de synchronisation est nécessaire.

## Ce que ce n'est pas
Pas un thème pensé pour ton site.
Aucune licence déclarée au catalogue.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est le thème interne d'un site précis.

