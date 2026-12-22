---
schema: 1
depot: postalserver/postal
source_readme_sha: cd12bd3c9dae6282
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# postalserver/postal

> **Serveur de courriel auto-hébergé** pour les sites web, à la place de services comme SendGrid.

## Le problème
Les services d'envoi sont payants et détiennent tes messages et ta réputation d'envoi.

## Ce que ça fait vraiment
Application Ruby on Rails avec interface web et API HTTP.
Un serveur SMTP reçoit, des workers traitent la file et un client SMTP livre.
Signature DKIM, filtres anti-spam, webhooks et métriques Prometheus.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateurs et API"] --> CT["app/controllers"]
  CT --> DB["Base principale"]
  SMTP["smtp_server"] --> Q["message_dequeuer"]
  Q --> MDB["lib/postal/message_db"]
  Q --> W["app/lib/worker"]
  W --> OUT["smtp_client"]
  W --> WH["webhooks"]
```

## Essayer
Aucune commande documentée dans le README ; voir les instructions d'installation.

## Coût et pièges
Gratuit, MIT, mais serveur, base de données, DNS et réputation d'adresse IP à gérer toi-même. Ruby est nécessaire.

## Ce que ce n'est pas
Pas une messagerie pour lire ses courriels.
Ne garantit pas la délivrabilité.

## Alternatives
- SendGrid, Mailgun, Postmark : services gérés cités par le README, plus simples à exploiter.

## Pour toi
À ignorer, car exploiter un serveur de courriel coûte plus que les quelques alertes d'un pipeline, qu'un service géré couvre.

