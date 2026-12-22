---
schema: 1
depot: zulip/zulip-flutter
source_readme_sha: f0c6a94b8ad7cfd5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# zulip/zulip-flutter

> **Application mobile officielle** Zulip pour Android et iOS, écrite en Flutter.

## Le problème
Suivre sur mobile des discussions d'équipe organisées par fils demande un client dédié.

## Ce que ça fait vraiment
Se connecte à un serveur Zulip (9.0 ou plus), affiche messages et non-lus, permet d'écrire et reçoit les notifications.
Elle a remplacé en juin 2025 l'ancienne application React Native.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["lib/api/core.dart"] --> ROUTE["lib/api/route"]
  ROUTE --> STORE["lib/model/store.dart"]
  STORE --> MSG["message_list.dart"]
  MSG --> ML["widgets/message_list.dart"]
  NREC["notifications/receive.dart"] --> STORE
```

## Essayer
```bash
flutter channel main
flutter upgrade
flutter run
tools/check
```

## Coût et pièges
Application gratuite ; il faut un compte sur un serveur Zulip. Le développement suit la branche `main` de Flutter, sans version épinglée.

## Ce que ce n'est pas
Pas le serveur Zulip.
Pas compatible avec les serveurs antérieurs à la 9.0.

## Alternatives
- zulip-mobile : ancienne application React Native, remplacée.

## Pour toi
Ignorer : à installer seulement si ton équipe utilise Zulip ; rien à reprendre pour le data, hormis une bonne discipline de tests.

