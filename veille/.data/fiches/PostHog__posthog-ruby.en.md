# PostHog/posthog-ruby

> **Ruby SDK** for sending events and evaluating PostHog feature flags.

## The problem
Instrumenting a Ruby application by hand means managing batches, sending and flags.

## What it actually does
Batches messages and sends them with a worker.
Evaluates feature flags, with Rails integration and exception capture, and an MCP module.

## How it is wired
```mermaid
flowchart TD
  R["posthog-rails railtie.rb"] --> C["client.rb"]
  C --> F["feature_flags.rb"]
  C --> B["message_batch.rb"]
  B --> W["send_worker.rb"]
  W --> T["transport.rb"]
  M["mcp/sink.rb"] --> C
```

## Trying it
No documented commands: examples are in the official documentation.

## Cost and gotchas
You need a PostHog project and its key; billing follows event volume.

## What it is not
Not PostHog itself: only the Ruby server-side client.

## Alternatives
Not documented.

## For you
Skip: useful only for a Ruby application already connected to PostHog.
