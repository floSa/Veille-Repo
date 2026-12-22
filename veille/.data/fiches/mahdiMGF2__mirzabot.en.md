# mahdiMGF2/mirzabot

> A **Telegram bot** for selling VPN subscriptions with automatic configuration creation.

## The problem
Selling VPN by hand means tracking payments, accounts and renewals.
Each configuration has to be created on the panel.

## What it actually does
The bot takes payments (card, cryptocurrencies, Iranian gateways), creates configurations on 13 types of panels and handles renewals.
It includes a Telegram Mini App, a web admin panel, resellers and cron jobs.
The paid Pro version adds analytics and modules.

## How it is wired
```mermaid
flowchart TD
  BOT["index.php"] --> PM["panels.php"]
  MINI["api/miniapp.php"] --> PM
  BOT --> PAY["payment/variza_webhook.php"]
  BOT --> SH["function.php"]
  PM --> VPN["panneaux VPN"]
  SH --> DB[("MySQL")]
  CRON["cronbot"] --> PM
```

## Trying it
```bash
curl -o install.sh -L https://raw.githubusercontent.com/mahdiMGF2/mirzabot/main/install.sh && bash install.sh
```

## Cost and gotchas
A blank Ubuntu server, a domain, a Telegram token and a VPN panel; the script runs as root, so read it first.
AGPL-3.0; documentation in Persian.

## What it is not
It is not a VPN server: it drives existing panels.
The legality of reselling depends on the country.

## Alternatives
No alternative named in the README.

## For you
Skip it: VPN commerce, unrelated to data, with payments you have to secure yourself.
