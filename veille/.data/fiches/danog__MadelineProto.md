---
schema: 1
depot: danog/MadelineProto
source_readme_sha: 0a5ce5ebd4dc1395
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# danog/MadelineProto

> Bibliothèque PHP asynchrone pour piloter Telegram via MTProto, comme un client officiel.

## Le problème
L'API Bot de Telegram limite ce qu'un programme peut faire.
Implémenter MTProto soi-même est long et risqué.

## Ce que ça fait vraiment
Se connecte avec un numéro de téléphone ou un jeton de bot, sans passer par l'API Bot.
Envoie messages et fichiers, distribue les mises à jour à des gestionnaires d'événements et accepte des plugins.
Gère appels, discussions de groupe et conversations secrètes ; le code TL est généré par des outils.
Peut stocker son état dans MySQL, Postgres ou Redis et exposer des métriques.

## Comment c'est branché
```mermaid
flowchart TD
  EX["examples/bot.php"] --> API["src/API.php"]
  API --> MT["MTProtoTools"]
  MT --> ST["Stream"]
  MT --> EH["EventHandler"]
  TL["tools/TL"] --> MT
  API --> TG["Tgcalls"]
```

## Essayer
```bash
# Aucune commande shell documentée : le README fournit un script PHP
# qui télécharge https://phar.madelineproto.xyz/madeline.php
```

## Coût et pièges
PHP 8.2 ou plus, avec plusieurs extensions, et un accès à l'API Telegram à demander.
Automatiser un compte personnel expose aux limitations de débit (FLOOD_WAIT). AGPL-3.0.

## Ce que ce n'est pas
Pas un bot prêt à l'emploi : il faut écrire le code.
L'AGPL impose de publier les sources d'un service en ligne qui l'intègre.

## Alternatives
Aucune bibliothèque concurrente nommée dans le README.

## Pour toi
Intéressant pour collecter des messages Telegram dans un pipeline, mais PHP et l'AGPL pèsent si ta pile est Python.

