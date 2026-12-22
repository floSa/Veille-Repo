---
schema: 1
depot: civicrm/civicrm-core
source_readme_sha: b69bd417b5587b83
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# civicrm/civicrm-core

> **CRM libre pour associations et ONG, autonome ou intégré à un gestionnaire de contenu.**

## Le problème
Les associations doivent suivre membres, contacts et campagnes, avec des CRM commerciaux pensés pour la vente.

## Ce que ça fait vraiment
Application PHP autonome ou module pour Backdrop, Drupal, Joomla et WordPress.
Les entités sont décrites dans des schémas puis générées en code et SQL.
Les API v3 et v4 servent les formulaires, la recherche et les extensions.

## Comment c'est branché
```mermaid
flowchart TD
  SCH["schema/Core"] --> XML["xml/GenCode.php"]
  XML --> CRM["CRM/Core"]
  CRM --> TPL["templates/CRM"]
  CIV["Civi/Core"] --> A4["Civi/Api4"]
  EXT["ext/afform"] --> A4
  A4 --> CRM
```

## Essayer
Aucune commande documentée dans le README : voir civicrm.org/download.

## Coût et pièges
Gratuit, mais il faut un hébergement PHP et une base SQL. Le support payant existe chez des prestataires. L'AGPL impose de publier les modifications d'un service exposé.

## Ce que ce n'est pas
Ce n'est pas un CRM commercial généraliste. Les anomalies se signalent sur GitLab, pas sur GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est un logiciel métier associatif, sauf mission précise sur les données d'une ONG.

