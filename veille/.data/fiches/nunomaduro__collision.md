---
schema: 1
depot: nunomaduro/collision
source_readme_sha: cd557a16566cdf62
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# nunomaduro/collision

> **Paquet PHP** qui rend lisibles les erreurs en ligne de commande, notamment sous Laravel.

## Le problème
Les traces d'erreur PHP brutes en console sont difficiles à lire.

## Ce que ça fait vraiment
S'appuie sur Whoops : le `Provider` enregistre le `Handler`, qui confie le rendu au `Writer` avec coloration du code et des arguments.
Des adaptateurs Laravel et PHPUnit branchent ce rendu sur les exceptions et les résultats de tests.
Inclus dans Laravel.

## Comment c'est branché
```mermaid
flowchart TD
  PROV["Provider.php"] --> HAND["Handler.php"]
  HAND --> WRIT["Writer.php"]
  WRIT --> HIGH["Highlighter.php"]
  CSP["CollisionServiceProvider.php"] --> EH["ExceptionHandler.php"]
  EH --> HAND
  CSP --> TC["TestCommand.php"]
  TC --> PRN["DefaultPrinter.php"]
```

## Essayer
```bash
composer require nunomaduro/collision --dev
```

## Coût et pièges
Gratuit ; PHP 8.2 ou plus. La version à choisir dépend de celle de Laravel, PHPUnit et Pest.

## Ce que ce n'est pas
Pas un outil de supervision en production : il est installé en dépendance de développement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : écosystème PHP, sans rapport avec la data ni l'IA.

