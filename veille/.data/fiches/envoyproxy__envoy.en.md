# envoyproxy/envoy

> **Network proxy** at the edge, in the middle or beside services, for infrastructure teams.

## The problem
In a microservices system, routing, load balancing, retries and metrics get rewritten in every service.
These behaviours diverge and become hard to observe.

## What it actually does
Accepts connections on listeners, passes them through a filter chain, then picks an upstream cluster.
The cluster manager spreads the load across instances.
Configuration is pushed live through the xDS APIs.
An admin interface and stats and log outputs come with it.

## How it is wired
```mermaid
flowchart TD
  E["Clients externes"] --> L["Listeners et connexions"]
  L --> F["Chaîne de filtres"]
  F --> C["Cluster Manager"]
  C --> U["Services amont"]
  D["Configuration xDS"] --> L
  D --> C
  C --> O["Stats et logs"]
```

## Trying it
No documented command in the README, which points to the official documentation and examples.

## Cost and gotchas
Free, but you host it yourself; xDS configuration often implies a control plane you have to provide.
The ppc64le build is best effort, outside the security policy.

## What it is not
It is not a control plane: it receives the configuration, it does not decide it.
It is not an application server, and the README does not explain how to install it.

## Alternatives
No alternative named in the README.

## For you
Watch: useful when serving models behind several services, but oversized for a single inference endpoint.
