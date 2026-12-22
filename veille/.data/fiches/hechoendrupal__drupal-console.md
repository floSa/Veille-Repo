---
schema: 1
depot: hechoendrupal/drupal-console
source_readme_sha: 7883a1e83d9ee0f4
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# hechoendrupal/drupal-console

> **Ancienne ligne de commande** Drupal pour générer du code et déboguer, désormais arrêtée.

## Le problème
Écrire à la main le code répétitif d'un module Drupal est long.

## Ce que ça fait vraiment
Génère des squelettes à partir de gabarits Twig et propose des commandes de débogage et de gestion du site. Le projet annonce son arrêt : Drush a repris ces fonctions.

## Comment c'est branché
```mermaid
flowchart TD
  BI["bin/drupal.php"] --> AP["src/Application.php"]
  AP --> BO["DrupalKernel.php"]
  AP --> SV["config/services"]
  SV --> CG["Command/Generate"]
  CG --> GE["src/Generator"]
  GE --> TW["templates twig"]
```

## Essayer
```bash
drupal
vendor/bin/drupal
drupal init
```

## Coût et pièges
Demande PHP 5.5.9 ou plus et une installation Drupal, via Composer. Plus de maintenance à attendre.

## Ce que ce n'est pas
Pas un outil à adopter pour un nouveau projet : ses auteurs le déclarent terminé.

## Alternatives
Drush, cité par le README comme son successeur.

## Pour toi
À ignorer : projet arrêté et hors du domaine data et IA.

