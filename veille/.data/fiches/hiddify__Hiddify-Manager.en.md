# hiddify/Hiddify-Manager

> **Multi-user panel** of anti-censorship proxies, to install on your own server.

## The problem
Setting up and managing several censorship circumvention protocols by hand is technical.

## What it actually does
Installs Xray, SingBox, WARP and a Telegram proxy, with more than 20 protocols.
Manages users, time and traffic quotas, several domains and administrators.
Backs up every six hours and updates itself.
Optimized for China, Russia and Iran.

## How it is wired
```mermaid
flowchart TD
  IN["scripts/install.sh"] --> AP["apply_configs.sh"]
  PN["services/panel/app.py"] --> DB["services/mysql"]
  FW["services/firewall"] --> HA["services/haproxy"]
  AP --> XR["services/xray"]
  HA --> XR
  HA --> HC["services/hiddify-core"]
```

## Trying it
No command documented in the README: the tutorials are on the project website.

## Cost and gotchas
Server at your expense, Ubuntu 22.04 tested. Close ports other than 22, 80 and 443.
Legality depends on the country.

## What it is not
Not a turnkey hosted VPN nor a guarantee of undetectability.

## Alternatives
None named in the README.

## For you
Ignore: anti-censorship infrastructure, outside the data and MLOps field.
