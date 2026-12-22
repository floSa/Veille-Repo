---
schema: 1
depot: 4jean/lav_sms
source_readme_sha: 1d180b1358ddee90
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# 4jean/lav_sms

> **Gestion scolaire** en Laravel 8 pour écoles et collèges, avec sept types de comptes.

## Le problème
Notes, paiements, emplois du temps et bibliothèque sont souvent suivis séparément.
Parents et élèves n'y ont pas d'accès direct.

## Ce que ça fait vraiment
Il gère classes, matières, examens, barèmes et frais de scolarité.
Il imprime bulletins et reçus, et donne à chaque rôle ses propres écrans.
Une partie (calendrier, pages bibliothécaire et comptable) est encore en chantier.

## Comment c'est branché
```mermaid
flowchart TD
  PUB["public/index.php"] --> RT["routes/"]
  RT --> HTTP["app/Http"]
  HTTP --> REPO["app/Repositories"]
  REPO --> MOD["app/Models"]
  MOD --> MIG["database/migrations"]
  HTTP --> VIEW["resources/views"]
```

## Essayer
```bash
composer install
php artisan migrate
php artisan db:seed
```

## Coût et pièges
Gratuit, mais il faut PHP, composer et une base de données. Les comptes semés ont le mot de passe `cj` : les changer. Laravel 8 est ancien.

## Ce que ce n'est pas
Pas un produit fini ni maintenu récemment.
Pas prêt à héberger des données d'élèves sans revue de sécurité.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est une application PHP ancienne sans composant data ou IA.

