---
schema: 1
depot: bcit-ci/CodeIgniter
source_readme_sha: ea97e3c4667ccf14
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# bcit-ci/CodeIgniter

> **Framework PHP MVC**, version 3 héritée, pour maintenir des sites web existants.

## Le problème
Écrire un site PHP de zéro oblige à refaire routage, accès aux données et sessions.

## Ce que ça fait vraiment
`index.php` démarre le cœur, le routeur choisit un contrôleur d'après `config/routes.php`.
Le chargeur fournit bibliothèques, helpers et accès à la base avec constructeur de requêtes.
La vue produite est envoyée par la classe de sortie.

## Comment c'est branché
```mermaid
flowchart TD
  IX["index.php"] --> CI["system/core/CodeIgniter.php"]
  CI --> RT["Router.php"]
  CF["config/routes.php"] --> RT
  RT --> CT["application/controllers"]
  CT --> LD["Loader.php"]
  LD --> DB["database/DB_driver.php"]
  CT --> OP["Output.php"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au guide utilisateur.

## Coût et pièges
Gratuit, MIT. PHP 5.6 ou plus récent recommandé. Branche en maintenance, avec surtout des correctifs de sécurité.

## Ce que ce n'est pas
Pas la version actuelle du framework : c'est CodeIgniter 4.
Pas un choix pour un nouveau projet.

## Alternatives
- CodeIgniter 4 : la version récente, à préférer pour tout nouveau développement.

## Pour toi
À ignorer, car c'est une branche héritée en PHP sans rapport avec la data ; seul un site existant à maintenir justifierait de s'y pencher.

