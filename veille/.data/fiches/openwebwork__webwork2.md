---
schema: 1
depot: openwebwork/webwork2
source_readme_sha: 84701f02a1357f23
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# openwebwork/webwork2

> **Système de devoirs en ligne pour cours de mathématiques et de sciences, côté enseignants.**

## Le problème
Créer et corriger à la main des exercices de mathématiques pour de grandes classes est lourd.

## Ce que ça fait vraiment
Application Perl sur Mojolicious qui sert les devoirs et les corrige en ligne.
Une bibliothèque de plus de 30 000 problèmes l'accompagne (OPL).
Authentification LTI et CAS configurables.

## Comment c'est branché
```mermaid
flowchart TD
  M["Mojolicious/WeBWorK.pm"] --> W["lib/WeBWorK.pm"]
  W --> C["ContentGenerator"]
  C --> L["system.html.ep"]
  W --> MC["modelCourse"]
  D["Dockerfile"] --> DC["docker-compose.dist.yml"]
  DC --> M
```

## Essayer
Aucune commande documentée dans le README ; voir les manuels d'installation du wiki.

## Coût et pièges
Gratuit ; licence à vérifier. Héberger un serveur demande de l'administration (Perl, Docker).

## Ce que ce n'est pas
Pas un LMS complet.
Le README ne fournit pas d'instructions d'installation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si tu enseignes : la bibliothèque de problèmes de statistiques peut alors servir.

