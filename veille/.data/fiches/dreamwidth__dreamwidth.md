---
schema: 1
depot: dreamwidth/dreamwidth
source_readme_sha: 0f2281b3ad45fde3
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# dreamwidth/dreamwidth

> **Plateforme de blogs communautaires en Perl, dérivée de LiveJournal.**

## Le problème
Héberger une communauté de journaux demande une plateforme complète.
Le README ne détaille pas le besoin.

## Ce que ça fait vraiment
Application web Perl servie par Plack.
Les requêtes passent par les modules `DW` et `LJ` puis les gabarits de `views/`.
Des workers traitent les tâches asynchrones.

## Comment c'est branché
```mermaid
flowchart TD
  AP["app.psgi"] --> DW["cgi-bin/DW/"]
  DW --> LJ["cgi-bin/LJ/"]
  DW --> VW["views/"]
  VW --> SC["schemes/"]
  WK["bin/worker/"] --> LJ
  ET["etc/docker/"] --> AP
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Perl et plusieurs composants serveur à exploiter. Le README annonce une licence GPL, non identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas un moteur de blog simple à installer.
La configuration auto-hébergée vise les petites installations.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : pile Perl ancienne et usage sans rapport avec la data ou le MLOps.

