# gurucomputing/headscale-ui

> **Web interface** for administering a Headscale server, the self-hosted alternative to Tailscale coordination.

## The problem
Headscale is driven from the command line, which makes managing devices and users awkward.

## What it actually does
Static Svelte site served under `/web`, which calls the Headscale API with an API key.
Manages devices, users and settings.
Available as a Docker image on ports 8080 and 8443, with a self-signed certificate.

## How it is wired
```mermaid
flowchart TD
  BR["Navigateur"] -->|"/web"| PX["Proxy inverse Caddy ou Traefik"]
  PX --> UI["Conteneur headscale-ui"]
  PX -->|"API"| HS["Serveur headscale"]
  CFG["config.yaml"] --> HS
  GA["GitHub Actions"] --> REG["ghcr.io"]
  REG --> UI
```

## Trying it
The README gives a `docker-compose` with the images `headscale/headscale:stable` and `ghcr.io/gurucomputing/headscale-ui:latest`. Then, for the key:
```bash
headscale apikeys create
```

## Cost and gotchas
Reverse proxy mandatory: same subdomain as Headscale, otherwise configure CORS. Raw IPs and ports do not work.
Check the version compatibility table and the change of default ports.

## What it is not
It is not a VPN server: without Headscale, the interface is useless.

## Alternatives
None named in the README.

## For you
Skip, unless you already run a Headscale network for your compute machines.
