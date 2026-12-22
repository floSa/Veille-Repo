# rabbitmq/rabbitmq-delayed-message-exchange

> RabbitMQ plugin delaying message delivery, abandoned by its maintainers.

## The problem
RabbitMQ did not offer per-message delayed delivery.

## What it actually does
Adds an `x-delayed-message` exchange: the `x-delay` header holds the message back, in milliseconds.
Stored on a single node in Mnesia.
Intended for delays of a day or two at most.

## How it is wired
```mermaid
flowchart TD
  APP["app.erl"] --> SUP["sup.erl"]
  SUP --> SRV["rabbit_delayed_message.erl"]
  EXT["exchange_type.erl"] --> SRV
  SRV --> U["utils.erl"]
  T["plugin_SUITE.erl"] --> EXT
```

## Trying it
```bash
rabbitmq-plugins directories -s
rabbitmq-plugins enable rabbitmq_delayed_message_exchange
```

## Cost and gotchas
Messages are lost if the node goes down or the plugin is disabled. Mnesia is removed in RabbitMQ 4.3.

## What it is not
Not a long-term scheduler, nor suited to hundreds of thousands of messages.

## Alternatives
No repo named; the README points to the quorum queues of RabbitMQ 4.4 and to the dead lettering plus TTL combination.

## For you
Skip: abandoned, use the native delays of quorum queues.
