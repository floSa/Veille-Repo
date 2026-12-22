# phpipam/phpipam

> **Web application for IP address management, for network administrators.**

## The problem
Tracking subnets and addresses in a spreadsheet leads to conflicts.
A shared source of truth is missing.

## What it actually does
Web interface and REST API in PHP on top of a MySQL database.
An LDAP directory integration is included.
An online demo is available.

## How it is wired
```mermaid
flowchart TD
  ix["index.php"] --> pages["public/app"]
  api["public/api"] --> fapi["functions/api"]
  pages --> cls["functions/classes"]
  fapi --> cls
  cls --> db["db/SCHEMA.sql"]
  cls --> ldap["functions/adLDAP"]
```

## Trying it
```bash
php functions/scripts/reset-admin-password.php
```
This command only resets the password; installation is documented elsewhere.

## Cost and gotchas
PHP and MySQL required; change the default login `Admin / ipamadmin`.
Docker images are community-maintained; 1,844 open issues; license not detected.

## What it is not
It is not a DHCP or DNS server.
Behind a reverse proxy, the X_FORWARDED headers must be filtered.

## Alternatives
No alternative named in the README.

## For you
Skip it: a network administration tool, with no role for a data / AI profile.
