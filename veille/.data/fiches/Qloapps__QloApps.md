---
schema: 1
depot: Qloapps/QloApps
source_readme_sha: 6522b2dc681f3111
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

# Qloapps/QloApps

> **Système de réservation** hôtelière et site marchand, pour hôtels indépendants ou chaînes.

## Le problème
Un hôtel veut vendre ses chambres en direct et gérer les réservations au même endroit.

## Ce que ça fait vraiment
Application PHP de type PrestaShop : site public, réservation, paiement, back-office des chambres et tarifs.
Module dédié à l'inventaire hôtelier, extensible par modules.
API et export iCalendar.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.php"] --> DIS["Dispatcher.php"]
  DIS --> FC["FrontController.php"]
  FC --> MOD["hotelreservationsystem"]
  MOD --> CO["CheckoutProcess.php"]
  MOD --> OM["ObjectModel.php"]
  WS["webservice/dispatcher.php"] --> MOD
```

## Essayer
```bash
docker pull webkul/qloapps_docker
```

## Coût et pièges
PHP 8.1 à 8.4 et MySQL 5.7 à 8.4, plusieurs extensions PHP ; certificat SSL pour les paiements. Licence OSL-3.0.

## Ce que ce n'est pas
Pas un service hébergé clé en main.
Les identifiants de démonstration ne sont pas à réutiliser.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : logiciel métier hôtelier en PHP, hors d'un profil data.

