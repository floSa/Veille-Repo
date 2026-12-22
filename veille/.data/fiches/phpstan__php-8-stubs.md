---
schema: 1
depot: phpstan/php-8-stubs
source_readme_sha: 45244e9399286f11
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# phpstan/php-8-stubs

> **Stubs PHP 8 extraits de php-src**, utilisés par PHPStan pour connaître les signatures natives.

## Le problème
Un analyseur statique doit connaître les signatures des classes et fonctions natives selon la version.
Les écrire à la main mène à des erreurs.

## Ce que ça fait vraiment
Fournit des stubs de PHP 8.0 à 8.5, annotés par version d'ajout et de retrait.
Couvre le noyau, 69 extensions et 6 SAPI.
Un script les extrait ; l'intégration continue quotidienne publie des versions.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["extractor/extract.php"] --> SZ["stubs/Zend"]
  EXT --> SE["stubs/ext"]
  EXT --> SS["stubs/sapi"]
  SZ --> MAP["Php8StubsMap.php"]
  SE --> MAP
  SS --> MAP
```

## Essayer
Aucune commande shell documentée ; l'usage se fait en PHP avec la classe Php8StubsMap.

## Coût et pièges
PHP requis. Le dossier stubs porte sa propre licence PHP-3.01, distincte de la licence MIT du dépôt.

## Ce que ce n'est pas
Ce n'est pas un analyseur : c'est la matière première de PHPStan.
Ce n'est pas du code écrit à la main.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile au seul outillage PHP, pas à une pile data ou ML.

