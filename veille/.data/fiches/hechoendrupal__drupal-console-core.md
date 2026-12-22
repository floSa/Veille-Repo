---
schema: 1
depot: hechoendrupal/drupal-console-core
source_readme_sha: e1aa5374b5a321c0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# hechoendrupal/drupal-console-core

> **Socle partagé** des commandes de Drupal Console, outil en ligne de commande pour Drupal.

## Le problème
Plusieurs projets Drupal Console ont besoin des mêmes commandes et fonctions.

## Ce que ça fait vraiment
`Application.php` enregistre les commandes et les écouteurs d'événements.
Les commandes en chaîne lisent des fichiers YAML.
Les générateurs produisent des fichiers à partir de gabarits Twig.

## Comment c'est branché
```mermaid
flowchart TD
  BO["DrupalConsoleCore.php"] --> AP["src/Application.php"]
  SY["services.yml"] --> AP
  AP --> CO["src/Command/Command.php"]
  CO --> CH["ChainCommand.php"]
  CO --> GE["GenerateCommand.php"]
  GE --> TR["TwigRenderer.php"]
  CH --> YM["config/chain/site-new.yml"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, projet PHP. Dernier push en septembre 2023 et aucune licence déclarée dans le catalogue.

## Ce que ce n'est pas
Ce n'est pas l'outil complet, seulement son noyau.
Le README tient en une phrase : le reste vient du code.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outillage Drupal en PHP, inactif et sans lien avec la data ou l'IA.

