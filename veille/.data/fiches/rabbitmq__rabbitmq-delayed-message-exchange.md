---
schema: 1
depot: rabbitmq/rabbitmq-delayed-message-exchange
source_readme_sha: bbbdd9e23265cd6a
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [archivé, licence à vérifier]
verdict: ignorer
---

# rabbitmq/rabbitmq-delayed-message-exchange

> Plugin RabbitMQ retardant la livraison de messages, abandonné par ses mainteneurs.

## Le problème
RabbitMQ ne proposait pas de livraison différée par message.

## Ce que ça fait vraiment
Ajoute un échange `x-delayed-message` : l'en-tête `x-delay` retient le message en millisecondes.
Stockage sur un seul nœud dans Mnesia.
Prévu pour des délais d'un jour ou deux au plus.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app.erl"] --> SUP["sup.erl"]
  SUP --> SRV["rabbit_delayed_message.erl"]
  EXT["exchange_type.erl"] --> SRV
  SRV --> U["utils.erl"]
  T["plugin_SUITE.erl"] --> EXT
```

## Essayer
```bash
rabbitmq-plugins directories -s
rabbitmq-plugins enable rabbitmq_delayed_message_exchange
```

## Coût et pièges
Perte des messages si le nœud tombe ou si le plugin est désactivé. Mnesia est retiré en RabbitMQ 4.3.

## Ce que ce n'est pas
Pas un ordonnanceur longue durée, ni adapté à des centaines de milliers de messages.

## Alternatives
Aucun dépôt nommé ; le README renvoie aux files quorum de RabbitMQ 4.4 et au couple dead lettering et TTL.

## Pour toi
À ignorer : abandonné, utiliser les délais natifs des files quorum.

