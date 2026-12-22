---
schema: 1
depot: openedx/edx-platform
source_readme_sha: f015390f93f1a53b
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# openedx/edx-platform

> **Plateforme de cours en ligne : création dans Studio et diffusion aux apprenants.**

## Le problème
Proposer des formations à grande échelle demande un outil d'auteur, un suivi des apprenants et une diffusion.

## Ce que ça fait vraiment
Monolithe Django avec deux services, CMS pour créer les cours et LMS pour les diffuser, partageant le code commun et le stockage de contenu. Les interfaces récentes sont des micro-frontends React à lancer séparément.

## Comment c'est branché
```mermaid
flowchart TD
  lms["lms/djangoapps"] --> core["openedx/core"]
  cms["cms/djangoapps"] --> core
  lms --> common["common/djangoapps"]
  cms --> store["xmodule/modulestore"]
  lms --> store
  env["lms/envs et cms/envs"] --> lms
```

## Essayer
```bash
./manage.py lms migrate
./manage.py lms runserver 18000
./manage.py cms runserver 18010
```

## Coût et pièges
MySQL 8, Mongo 7, Memcached, Python 3.12, Ubuntu 24.04. Le README juge l'exploitation non simple et recommande Tutor ou un prestataire, qui sera payant. AGPL-3.0.

## Ce que ce n'est pas
Pas une application autonome : sans les micro-frontends, l'interface est quasi absente. L'installation à nu est peu documentée.

## Alternatives
- Tutor : ce n'est pas un autre produit mais la distribution Docker recommandée.

## Pour toi
À ignorer sauf projet de plateforme de formation : le coût d'exploitation dépasse de loin un besoin interne modeste.

