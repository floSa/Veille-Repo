---
schema: 1
depot: hechoendrupal/drupal-console-extend-plugin
source_readme_sha: 642979dcb9b624c0
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# hechoendrupal/drupal-console-extend-plugin

> **Plugin Composer** qui découvre les commandes Drupal Console fournies par des paquets installés.

## Le problème
Les commandes livrées par des paquets tiers doivent être détectées sans configuration manuelle.

## Ce que ça fait vraiment
`Installer.php` s'accroche à Composer.
`ExtenderManager` et `Extender` repèrent les commandes à exposer et les enregistrent.

## Comment c'est branché
```mermaid
flowchart TD
  CJ["composer.json"] --> IN["src/Installer.php"]
  IN --> DI["DrupalConsoleInstaller.php"]
  IN --> EM["ExtenderManager.php"]
  EM --> EX["src/Extender.php"]
  PQ["phpqa.yml"] --> EM
```

## Essayer
```bash
composer require drupal/console-extend-plugin
```

## Coût et pièges
Gratuit. Il faut PHP et Composer. Dernier push en septembre 2023, licence non déclarée.

## Ce que ce n'est pas
Ce n'est pas Drupal Console : seulement le mécanisme de découverte.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : plomberie PHP pour Drupal, inactive et sans intérêt data.

