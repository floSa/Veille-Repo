# infosave2007/amneziavpnphp

> **PHP web panel** to deploy and administer AmneziaWG and other VPN servers.

## The problem
Managing VPN servers by hand, with their clients, quotas and expirations, quickly becomes tedious.

## What it actually does
It installs protocols over SSH, creates clients with QR codes, applies expirations and traffic limits and backs up servers. It imports wg-easy or 3x-ui and exposes a REST API with tokens. An optional AI assistant goes through OpenRouter.

## How it is wired
```mermaid
flowchart TD
  index["public/index.php"] --> router["Router.php"]
  router --> ctrl["ProtocolManagementController.php"]
  ctrl --> proto["ProtocolService.php"]
  proto --> ssh["Ssh.php"]
  server["VpnServer.php"] --> ssh
  cron["check_traffic_limits.php"] --> client["VpnClient.php"]
```

## Trying it
```bash
git clone https://github.com/infosave2007/amneziavpnphp.git
cd amneziavpnphp
cp .env.example .env
docker compose up -d
docker compose exec web composer install
```

## Cost and gotchas
Change the default credentials and `JWT_SECRET` before any exposure: the panel holds SSH access to the servers. The AI assistant requires an OpenRouter key.

## What it is not
It is not a VPN provider: the servers and their legal compliance are your responsibility.

## Alternatives
None compared; the README cites wg-easy and 3x-ui as import sources.

## For you
Skip: network administration outside the data field, with a sensitive panel to harden.
