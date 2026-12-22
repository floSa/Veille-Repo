---
schema: 1
depot: solidtime-io/solidtime
source_readme_sha: 5c1241cc175d80ed
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# solidtime-io/solidtime

> **Suivi du temps auto-hébergeable pour indépendants et agences, avec projets et taux facturables.**

## Le problème
Suivre le temps par client et facturer au bon taux finit dans des tableurs ou un SaaS fermé.
Les données d'activité sortent de chez soi.

## Ce que ça fait vraiment
Chronomètre le temps, organise clients, projets, tâches et membres, avec rôles et plusieurs organisations.
Taux facturables par projet, membre ou organisation.
Importe Toggl, Clockify et un CSV ; application Laravel et Vue avec API et panneau d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  SPA["Vue 3 et Inertia"] --> API["routes/api.php"]
  API --> CTL["Controllers/Api/V1"]
  CTL --> SVC["Services et Actions"]
  IMP["ImportService.php"] --> SVC
  SVC --> MOD["app/Models"]
  MOD --> PG["PostgreSQL"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux guides d'auto-hébergement et à un dépôt d'exemples.

## Coût et pièges
Auto-hébergement à exploiter toi-même, sinon offre cloud.
AGPL-3.0 : modifier et exposer le service oblige à publier les changements.

## Ce que ce n'est pas
Pas un outil de facturation ni de gestion de projet complet.
Les tickets et discussions rédigés par IA sont refusés par les mainteneurs.

## Alternatives
Aucune citée dans le README comme alternative ; Toggl et Clockify ne sont que des sources d'import.

## Pour toi
À surveiller si tu factures du conseil data : l'auto-hébergement garde le temps passé chez toi.

