---
schema: 1
depot: kivitendo/kivitendo-erp
source_readme_sha: e1822bcd6fa15633
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# kivitendo/kivitendo-erp

> **ERP web** en Perl pour le marché allemand : articles, clients, devis, factures, préparation comptable.

## Le problème
Une petite entreprise allemande doit gérer stock, devis et factures en préparant sa comptabilité.

## Ce que ça fait vraiment
Gère articles, clients, fournisseurs, stock, offres, factures, recouvrement et CRM basique.
Les requêtes passent par CGI ou FastCGI vers les contrôleurs et les scripts historiques.
Les modèles accèdent à la base, dont le schéma évolue par scripts de migration, avec des plans comptables DATEV.

## Comment c'est branché
```mermaid
flowchart TD
  CGI["cgi/dispatcher.pl"] --> CTRL["SL/Controller"]
  BIN["bin/mozilla"] --> SLM["SL/AM.pm AR.pm"]
  CTRL --> DB["SL/DB"]
  SLM --> DB
  CTRL --> PRES["SL/Presenter"]
  PRES --> TPL["templates/design40_webpages"]
  DB --> SQL["sql/Pg-upgrade2"]
```

## Essayer
Aucune commande documentée. Le README renvoie à un guide d'installation en allemand et à un playbook ansible pour Ubuntu.

## Coût et pièges
Gratuit, pile Perl et base PostgreSQL à administrer. Documentation d'installation en allemand uniquement. Aucune licence déclarée au catalogue.

## Ce que ce n'est pas
Ce n'est pas un ERP complet de grande entreprise ni un logiciel adapté à la comptabilité française.
L'interface anglaise existe mais le produit reste pensé pour l'Allemagne.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : ERP métier en Perl pour le marché allemand, sans apport data ou IA.

