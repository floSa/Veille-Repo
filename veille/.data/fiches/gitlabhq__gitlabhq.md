---
schema: 1
depot: gitlabhq/gitlabhq
source_readme_sha: c96342e8c3e4060d
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [beaucoup de RAM]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# gitlabhq/gitlabhq

> **Miroir de GitLab**, plateforme Rails de gestion de code et CI/CD auto-hébergeable.

## Le problème
Assembler dépôts, revue de code, tickets et CI à partir d'outils séparés coûte en intégration.

## Ce que ça fait vraiment
Gestion de dépôts avec droits fins, merge requests, pipelines CI/CD, tickets, tableaux et wiki.
Trois éditions : CE (MIT), EE (propriétaire, source visible) et JiHu pour la Chine.
Le développement a lieu sur GitLab.com, pas sur GitHub.

## Comment c'est branché
```mermaid
flowchart TD
  U["utilisateur"] --> P["pipelines_controller.rb"]
  U --> G["glql/base_controller.rb"]
  G --> Q["query_service.rb"]
  U --> L["lfs_storage_controller.rb"]
  L --> W["GitLab Workhorse"]
  L --> O["stockage objet"]
  P --> D["PostgreSQL"]
```

## Essayer
```bash
cp config/puma.example.development.rb config/puma.rb
```
L'installation recommandée passe par les paquets Omnibus ; le développement par le GDK.

## Coût et pièges
Pile lourde (Ruby 3.3, PostgreSQL 16.5, Redis 6). Les fonctions EE sont payantes.
Lire LICENSE : le dossier `/ee` n'est pas libre.

## Ce que ce n'est pas
Pas le dépôt canonique : ne pas y soumettre de tickets ni de merge requests.
Pas un outil qu'on installe à partir de ce clone pour un usage simple.

## Alternatives
- gitlab-foss : miroir sans code propriétaire.

## Pour toi
À surveiller : la CI/CD intégrée intéresse le MLOps, mais on passe par les paquets officiels ou GitLab.com, pas par ce miroir.

