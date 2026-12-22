# CodeWithCJ/SparkyFitness

> **Self-hosted nutrition, fitness and health tracking**, for those who want to keep their data.

## The problem
Covering nutrition, strength training and sleep requires several subscriptions that keep the data on their side.

## What it actually does
Server, web interface, mobile and watch apps.
Synchronizes Apple Health, Health Connect, Garmin, Fitbit, Withings and others.
Family profiles, reports and CSV import.
Entry by conversation or photo in beta, MCP server with your own model.

## How it is wired
```mermaid
flowchart TD
  FRONT["Frontend/src"] --> R["routes"]
  MOB["Mobile/src"] --> R
  GAR["Garmin/main.py"] --> R
  R --> S["services"]
  S --> M["models"]
  M --> DB["db"]
  SH["shared/src"] --> R
```

## Trying it
```bash
mkdir sparkyfitness && cd sparkyfitness
curl -L -o docker-compose.yml https://raw.githubusercontent.com/CodeWithCJ/SparkyFitness/main/docker/docker-compose.prod.yml
curl -L -o .env https://raw.githubusercontent.com/CodeWithCJ/SparkyFitness/main/docker/.env.simple.example
docker compose pull && docker compose up -d
```
Replace the values in `.env` before starting.

## Cost and gotchas
Free for non-commercial use; commercial use requires permission. Breaking changes are possible: read the release notes.

## What it is not
It is not open source: the code is only source-available.
It does not measure sleep or blood glucose, it imports that data.

## Alternatives
- wger: also self-hosted, cited in the comparison.

## For you
Skip on the professional side: personal use, and the license forbids free commercial reuse.
