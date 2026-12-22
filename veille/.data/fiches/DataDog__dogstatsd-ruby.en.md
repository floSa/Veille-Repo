# DataDog/dogstatsd-ruby

> **Ruby client for sending metrics and events to the Datadog agent.**

## The problem
Instrumenting a Ruby application without blocking its requests requires buffered sending.
Without a client, you have to write the protocol by hand.

## What it actually does
Serialises metrics, events, service checks and tags.
Buffers them, then sends them through a dedicated thread over UDP or a Unix socket.
Detects the pod origin under Kubernetes.

## How it is wired
```mermaid
flowchart TD
  CLI["statsd.rb"] --> SER["serialization"]
  SER --> BUF["message_buffer.rb"]
  BUF --> SND["sender.rb"]
  SND --> FWD["forwarder.rb"]
  FWD --> UDP["udp_connection.rb"]
  FWD --> UDS["uds_connection.rb"]
```

## Trying it
```bash
gem install dogstatsd-ruby
```

## Cost and gotchas
You need Ruby, a running Datadog agent and a Datadog subscription. Creating instances without closing them leaks threads and sockets.

## What it is not
It is not a metrics server.
The `close` method is not yet thread-safe.

## Alternatives
None cited; it is a fork of Rein Henrichs' Statsd client.

## For you
Skip unless you run a Ruby application at a Datadog customer: data services are more often in Python.
