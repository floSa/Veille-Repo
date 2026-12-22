# hestiacp/hestiacp

> **Linux server administration panel** for web domains, mail, DNS and databases.

## The problem
Configuring each hosting service by hand is long and error-prone.

## What it actually does
The PHP interface calls `v-` shell scripts that share common functions.
Manages Apache, NGINX, PHP, Bind, mail, MariaDB or PostgreSQL, certificates and firewall.
A command line mirrors the interface.

## How it is wired
```mermaid
flowchart TD
  W["web/index.php"] --> WS["web/src"]
  WS --> B["bin/v-*"]
  B --> F["func/*.sh"]
  I["hst-install.sh"] --> ID["install/deb"]
  I --> B
  T["test/ bats"] --> B
```

## Trying it
```bash
wget https://raw.githubusercontent.com/hestiacp/hestiacp/release/install/hst-install.sh
bash hst-install.sh
bash hst-install.sh -h
```

## Cost and gotchas
Requires root and a fresh system; you need to know Linux administration. The name and logo are restricted.

## What it is not
Not to be installed on a server already in service, nor a container orchestrator.

## Alternatives
None named in the README.

## For you
Only for hosting classic sites; it brings nothing to model deployment.
