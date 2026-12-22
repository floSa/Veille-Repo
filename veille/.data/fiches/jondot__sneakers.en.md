# jondot/sneakers

> **Ruby background processing** on RabbitMQ, repository abandoned in favor of a successor.

## The problem
Consuming RabbitMQ queues concurrently requires plumbing.

## What it actually does
Worker classes read a queue, process the message then acknowledge it.
Retry handlers and metrics providers.
The `sneakers work` command starts the workers.

## How it is wired
```mermaid
flowchart TD
  A["bin/sneakers"] --> B["cli.rb"]
  B --> C["runner.rb"]
  C --> E["workergroup.rb"]
  E --> F["worker.rb"]
  F --> G["queue.rb"]
  F --> I["handlers/maxretry.rb"]
```

## Trying it
```bash
gem install sneakers
sneakers work Processor --require boot.rb
```

## Cost and gotchas
Ruby and a RabbitMQ server required, Redis in the example. The main branch requires Ruby 3.0 or later.

## What it is not
No longer maintained here: the community has migrated to a new name.
Not a message queue: RabbitMQ still has to be operated.

## Alternatives
ruby-amqp/kicks: official community continuation, the one to choose.

## For you
Skip: replaced repository, specific to Ruby; start from kicks if you maintain Ruby.
