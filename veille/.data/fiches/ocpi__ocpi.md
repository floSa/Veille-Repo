---
schema: 1
depot: ocpi/ocpi
source_readme_sha: 0a65b13b984dc889
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# ocpi/ocpi

> **Spécification OCPI** d'itinérance de recharge entre opérateurs de véhicules électriques.

## Le problème
Sans protocole commun, chaque opérateur de bornes devrait s'interfacer séparément avec chaque fournisseur.

## Ce que ça fait vraiment
Définit modules Locations, Sessions, CDR, Tariffs, Tokens, Commands et Charging Profiles.
La version 2.3.0 sépare le cœur des modules Payments et Bookings, sur des branches distinctes.
L'édition 2, avec la réconciliation de factures, est annoncée comme prévue.

## Comment c'est branché
```mermaid
flowchart TD
  C["Spécification cœur"] --> P["Module Payments"]
  C --> B["Module Bookings"]
  C --> L["mod_locations"]
  C --> S["mod_sessions"]
  C --> D["mod_cdrs"]
  C --> T["types.asciidoc"]
```

## Essayer
Aucune commande : c'est un document à lire, sur les branches `2.3.0/release/*`.

## Coût et pièges
Gratuit à lire. La branche `master` ne fait plus référence, et le développement d'OCPI 3 est réservé aux contributeurs de la fondation.

## Ce que ce n'est pas
Pas une implémentation ni un serveur. Les étiquettes de version ne couvrent pas encore Bookings 1.1.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller si tu traites des données de recharge : les schémas CDR et Sessions structurent les jeux à analyser.

