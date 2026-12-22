---
schema: 1
depot: MaikuB/flutter_local_notifications
source_readme_sha: e8a9f2f914082a68
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# MaikuB/flutter_local_notifications

> **Plugin Flutter** pour afficher des notifications locales sur mobile, bureau et web.

## Le problème
Chaque système gère les notifications locales avec sa propre API native.
Les écrire une à une dans une application Flutter est fastidieux.

## Ce que ça fait vraiment
Le plugin principal expose une API Dart et route selon la plateforme.
Android, iOS et macOS passent par du code natif ; Linux, Windows et web implémentent une interface commune.
La planification Android s'appuie sur un récepteur dédié.

## Comment c'est branché
```mermaid
flowchart TD
  F1["flutter_local_notifications_plugin.dart"] --> F2["platform_flutter_local_notifications.dart"]
  F2 --> P["flutter_local_notifications_platform_interface"]
  F2 --> A["FlutterLocalNotificationsPlugin.java"]
  F2 --> I["FlutterLocalNotificationsPlugin.m"]
  P --> L["notifications_manager.dart"]
  P --> W["plugin.cpp"]
```

## Essayer
Aucune commande documentée dans ce README : voir le README de chaque paquet et l'application d'exemple.

## Coût et pièges
Des réglages propres à chaque plateforme sont nécessaires.
Le catalogue n'indique aucune licence à la racine : à vérifier dans les paquets avant usage.

## Ce que ce n'est pas
Ce n'est pas un service de notifications push envoyées depuis un serveur.
Il ne s'utilise que dans une application Flutter.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors développement d'application Flutter : la brique est sans rapport avec la data ou le MLOps.

