---
schema: 1
depot: e621ng/glutamate
source_readme_sha: d133ff21b2aa4e51
ecrite_le: 2026-12-19
nature: app
deploiement: docker
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# e621ng/glutamate

> Code source du site e621.net, pour développeurs voulant l'étudier ou y contribuer.

## Le problème
Contribuer à un gros site communautaire exige un environnement de développement reproductible.

## Ce que ça fait vraiment
Application web servie par Docker Compose (Ruby/Rails, PostgreSQL, OpenSearch, d'après les mentions du README). Un script crée un compte admin local et génère un contenu d'exemple. Tests Ruby parallèles (rspec), tests JS (vitest), linters rubocop et eslint. Dev Container fourni.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["docker compose"] --> B["Application e621"]
  B --> C["PostgreSQL"]
  B --> D["OpenSearch"]
  E["rspec / vitest"] --> B
  F["populate"] --> C
```

## Essayer
```bash
cp .env.sample .env
docker compose run --rm e621 /app/bin/setup
docker compose up
```

## Coût et pièges
Gratuit. En production, 4 Go de RAM minimum et un serveur de base de données conseillé au-delà de cent mille posts. Le compte admin local utilise un mot de passe public : à ne pas reprendre en production. Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas une installation clé en main : aucun script de production, il faut découper les étapes selon ton infrastructure. Le contenu du site n'est pas inclus.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application web communautaire sans lien avec la data ou le MLOps, avec une licence à clarifier.

