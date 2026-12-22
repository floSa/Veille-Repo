---
schema: 1
depot: DataDog/dogstatsd-ruby
source_readme_sha: 9da16a9185847044
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# DataDog/dogstatsd-ruby

> **Client Ruby pour envoyer métriques et événements à l'agent Datadog.**

## Le problème
Instrumenter une application Ruby sans bloquer ses requêtes demande un envoi tamponné.
Sans client, il faut écrire le protocole à la main.

## Ce que ça fait vraiment
Sérialise métriques, événements, contrôles de service et tags.
Les tamponne puis les envoie par un thread dédié en UDP ou socket Unix.
Détecte l'origine du pod sous Kubernetes.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["statsd.rb"] --> SER["serialization"]
  SER --> BUF["message_buffer.rb"]
  BUF --> SND["sender.rb"]
  SND --> FWD["forwarder.rb"]
  FWD --> UDP["udp_connection.rb"]
  FWD --> UDS["uds_connection.rb"]
```

## Essayer
```bash
gem install dogstatsd-ruby
```

## Coût et pièges
Il faut Ruby, un agent Datadog en marche et un abonnement Datadog. Créer des instances sans les fermer fait fuiter threads et sockets.

## Ce que ce n'est pas
Ce n'est pas un serveur de métriques.
La méthode `close` n'est pas encore sûre entre threads.

## Alternatives
Aucune citée ; c'est un fork du client Statsd de Rein Henrichs.

## Pour toi
À ignorer sauf application Ruby chez un client Datadog : les services data sont plutôt en Python.

