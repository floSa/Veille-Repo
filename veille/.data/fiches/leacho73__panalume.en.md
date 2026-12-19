# leacho73/panalume

> Home Assistant app for designing a freely laid-out dashboard in the browser.

## The problem
Home Assistant dashboards require YAML and a rigid grid, poorly suited to wall-mounted tablets.

## What it actually does
A visual editor where cards can be placed and resized freely, with a sidebar, per-user views, kiosk mode, screensaver and live updates. More than 80 card types: energy (Octopus, Tibber, solar, Predbat), devices, media, cameras, calendar. Any text or style can be a Home Assistant template. It only talks to your Home Assistant, with no telemetry.

## How it is wired
```mermaid
flowchart LR
    A["Navigateur ou tablette"] --> B["Panalume : application Svelte"]
    B --> C["Serveur Panalume"]
    C --> D["Home Assistant"]
    C --> E["Volume /data : tableau de bord"]
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
```sh
docker run -d --name panalume --restart unless-stopped -p 8099:8099 \
  -v panalume:/data \
  -e HA_URL=http://homeassistant.local:8123 \
  -e HA_TOKEN=your-long-lived-token \
  -e PANALUME_PASSWORD=a-password-for-the-dashboard \
  ghcr.io/leacho73/panalume
```

## Cost and gotchas
Free, but you need a Home Assistant instance and a long-lived access token (prefer a non-admin user). Do not expose the port to the Internet. The author announces a beta until version 1.0.

## What it is not
Not a replacement for Home Assistant, only an interface. The energy cards mainly target UK setups.

## Alternatives
ha-fusion, which Panalume draws inspiration from and whose dashboard it can import.

## For you
Ignore: home automation for the home, unrelated to data, AI or MLOps work.
