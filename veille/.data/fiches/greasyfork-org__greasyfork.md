---
schema: 1
depot: greasyfork-org/greasyfork
source_readme_sha: b94244c199929975
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# greasyfork-org/greasyfork

> **Application du site Greasy Fork**, dépôt de scripts et styles utilisateur pour navigateurs.

## Le problème
Partager, mettre à jour et modérer des scripts utilisateur demande une plateforme.

## Ce que ça fait vraiment
Publie, recherche et synchronise des scripts et styles.
Offre discussions, signalement, modération et traductions.
Application Rails avec Turbo, Vite, MySQL, Sidekiq et Elasticsearch.

## Comment c'est branché
```mermaid
flowchart TD
  C["app/controllers"] --> MO["app/models"]
  C --> SV["app/services"]
  C --> V["app/views"]
  V --> JS["app/javascript"]
  MO --> DB["db/schema.rb"]
  SV --> LI["lib/script_importer"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Héberger une instance demande Ruby, MySQL ou MariaDB, Redis et Elasticsearch.

## Ce que ce n'est pas
Pas un gestionnaire de scripts côté navigateur.
Pas pensé comme produit clé en main à auto-héberger.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : code d'un site communautaire Rails, sans apport data ; on utilise plutôt le site lui-même.

