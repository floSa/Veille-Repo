# codedge-llc/pigeon

> **Elixir library** for sending push notifications to Apple, Google and Amazon.

## The problem
Each push provider has its own protocol and credentials.
Managing connections and queues by hand is tedious.

## What it actually does
It sends notifications to APNS, FCM v1 and ADM.
A dispatcher spreads sends across workers using one adapter per service.
You can create dispatchers at runtime or write your own adapter.

## How it is wired
```mermaid
flowchart TD
  P["lib/pigeon.ex"] --> DIS["dispatcher.ex"]
  DIS --> WK["dispatcher_worker.ex"]
  WK --> ADP["adapter.ex"]
  ADP --> APNS["apns.ex"]
  ADP --> FCM["fcm.ex"]
  APNS --> CON["http/connection.ex"]
  FCM --> CON
```

## Trying it
```bash
mix test
mix coveralls.html
```
The dependency to add in `mix.exs` is `{:pigeon, "~> 2.1"}`.

## Cost and gotchas
Free, MIT, Elixir 1.16 or later. You need the credentials for each service.
The tests require environment variables.

## What it is not
It is not a hosted push service.
It is not a device-side SDK.

## Alternatives
No alternative named in the README.

## For you
Skip: mobile notifications in Elixir, outside the usual data stack.
