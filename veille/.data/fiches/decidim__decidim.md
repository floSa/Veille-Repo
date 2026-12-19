---
schema: 1
depot: decidim/decidim
source_readme_sha: 08afa0f3332e1368
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# decidim/decidim

> Framework Ruby on Rails de démocratie participative pour mairies, associations et organisations.

## Le problème
Organiser consultations, budgets participatifs et assemblées en ligne exige un outil complet, transparent et auditable.

## Ce que ça fait vraiment
Un générateur crée une application Rails à partir de gems modulaires : espaces de participation (processus, initiatives, assemblées) et composants (propositions, réunions, budgets, redevabilité, commentaires). Une API et des modules d'authentification (OmniAuth) et d'autorisation s'ajoutent.

## Comment c'est branché
```mermaid
flowchart TD
  ADM["Administration engine.rb"] --> CORE["Core Engine"]
  PRO["Processes"] --> CORE
  INI["Initiatives"] --> CORE
  MEE["Meetings"] --> CORE
  PROP["Proposals"] --> CORE
  API["API Engine"] --> CORE
```

## Essayer
```bash
gem install decidim
decidim decidim_application
```

## Coût et pièges
Gratuit. Il faut un environnement Ruby on Rails (Ruby n'est pas dans la liste des prérequis). Licence AGPL-3.0 : toute application mise en production doit être publiée sous la même licence.

## Ce que ce n'est pas
Pas un outil data : c'est une plateforme web civique à héberger et maintenir. Les API internes des modules peuvent changer avant la version 1.0.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : plateforme de démocratie participative en Rails, hors de ton périmètre data / IA / MLOps.

