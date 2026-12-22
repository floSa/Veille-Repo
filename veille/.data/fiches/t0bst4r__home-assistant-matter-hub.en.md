# t0bst4r/home-assistant-matter-hub

> **Matter bridge** exposing Home Assistant entities to Alexa, Apple Home or Google Home.

## The problem
Linking Home Assistant to voice assistants often goes through the cloud or port forwarding.

## What it actually does
Simulates Matter bridges locally. The backend reads entities, creates a Matter endpoint per entity, and a React interface manages the bridges.

## How it is wired
```mermaid
flowchart TD
  CLI["cli.ts"] --> HA["home-assistant-client.ts"]
  HA --> BR["bridge-service.ts"]
  BR --> EP["entity-endpoint.ts"]
  WA["web-api.ts"] --> BR
  UI["BridgesPage.tsx"] --> WA
```

## Trying it
No command in the README: it points to the installation documentation.

## Cost and gotchas
Requires Home Assistant. Project stopped since January 2026 and repository archived: no fixes or support, 171 open issues.

## What it is not
Not a project to install today: the author himself recommends moving to a fork.

## Alternatives
- RiDDiX/home-assistant-matter-hub: fork recommended by the author.

## For you
Skip: archived, and in any case outside the data and MLOps field.
