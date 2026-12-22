---
schema: 1
depot: wyeworks/nucore-open
source_readme_sha: 15678940356e9911
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# wyeworks/nucore-open

> **Application Rails** de gestion de plateformes de recherche universitaires et de leurs instruments.

## Le problème
Réservations d'instruments, commandes et facturation entre laboratoires sont difficiles à suivre.

## Ce que ça fait vraiment
Contrôleurs, services et modèles, vues HAML, tâches récurrentes dans `lib/daemons`.
Modules optionnels : paiement, relais électriques, projets, séquençage Sanger, LDAP, SAML.

## Comment c'est branché
```mermaid
flowchart TD
  C["app/controllers"] --> S["app/services"]
  C --> V["app/views"]
  S --> M["app/models"]
  M --> DB["db/schema.rb"]
  R["lib/daemons"] --> M
```

## Essayer
```bash
./docker-setup.sh
docker-compose run app bundle exec rake demo:seed
docker-compose up
```

## Coût et pièges
Base Oracle ou MySQL. Les comptes de démo ont un mot de passe connu : ne pas les exposer.

## Ce que ce n'est pas
Pas un LIMS généraliste.
La personnalisation par établissement passe par un dépôt dérivé à synchroniser.

## Alternatives
Non documenté.

## Pour toi
À ignorer : gestion administrative de plateformes, sans volet data ou IA.

