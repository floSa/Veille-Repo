# rorygallagher2024/glasshouse

> Local server for rooted LG webOS TVs: dashboard, privacy and home automation.

## The problem
Connected TVs impose advertising, telemetry and manufacturer services, with no local control.

## What it actually does
Runs directly on the rooted TV and serves a web dashboard. Blocks ads and trackers, replaces the home screen, offers a remote control, screensavers, OLED tracking and an MQTT bridge for Home Assistant. Companion Android app.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["TV rootée (Homebrew Channel)"] --> B["Serveur Glasshouse"]
  B --> C["Dashboard web :8080"]
  B --> D["Pont MQTT"]
  D --> E["Home Assistant"]
  B --> F["App Android"]
```

## Trying it
```bash
# 1. Rooter la TV et installer le Homebrew Channel
# 2. Cloner le dépôt, puis depuis server/ :
./deploy.sh <ip-de-la-tv>
# 3. Ouvrir http://<ip-de-la-tv>:8080/
```

## Cost and gotchas
Free. The TV must be rooted (risk of bricking, warranty lost, no liability from the author). The dashboard has no authentication by default: never expose port 8080 to the Internet.

## What it is not
Not an official LG tool. Useless without a rooted TV.

## Alternatives
No alternative named in the README (Pane is mentioned as a community remote control, not as a competitor).

## For you
Ignore: a home automation project unrelated to data, AI or MLOps; only worth it if you have an LG TV and a Home Assistant.
