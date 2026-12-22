# osTicket/osTicket

> PHP web support ticket system, for help desk teams.

## The problem
Requests arriving by email, phone and forms get lost without shared tracking.

## What it actually does
Creates tickets from the web, email or phone and assigns them to agents.
Customer portal, `scp/` agent panel, API and cron tasks.
Translatable interface.

## How it is wired
```mermaid
flowchart TD
  U(("Client")) --> WS["index.php"]
  WS --> CI["include/client"]
  WS --> SI["scp/"]
  API["api/index.php"] --> BL["include/"]
  CI --> BL
  SI --> BL
  BL --> DB[("MySQL")]
```

## Trying it
```bash
git clone https://github.com/osTicket/osTicket
cd osTicket
php manage.php deploy --setup /var/www/htdocs/osticket/
```

## Cost and gotchas
Free, GPL-2.0, commercial support available. PHP 8.2 to 8.4, MySQL and Apache or IIS; 1,233 open issues.

## What it is not
Not a service hosted by this repository.
Not a technical monitoring tool.

## Alternatives
No alternative repository named in the README.

## For you
Skip: PHP helpdesk, useful only if your team has to set one up.
