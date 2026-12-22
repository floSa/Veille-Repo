# bugzilla/bugzilla

> **Self-hosted web bug tracker**, maintained by volunteers from the Mozilla community.

## The problem
Without a tracking tool, bugs get lost between emails and discussions.

## What it actually does
Each function is a Perl CGI script at the root: search, attachments, administration.
The `Bugzilla.pm` core handles bugs, authentication and database access.
Templates produce the pages; an API and extensions round it out.

## How it is wired
```mermaid
flowchart TD
  BL["buglist.cgi"] --> CORE["Bugzilla.pm"]
  ATT["attachment.cgi"] --> CORE
  CORE --> BUG["Bugzilla/Bug.pm"]
  CORE --> DB["Bugzilla/DB"]
  SETUP["checksetup.pl"] --> DB
  WS["Bugzilla/WebService"] --> BUG
  BL --> TPL["template/en"]
```

## Trying it
```bash
docker compose up
BZ_ALLOW_UNSAFE_UTF8_CONVERSION=1 docker compose up
```

## Cost and gotchas
Free, MPL-2.0. The second command forces a UTF-8 conversion: back up first.
The administrator address and password are displayed in the console.

## What it is not
It is not a complete project management tool.
The Docker startup is for trying it out, not for production operation.

## Alternatives
None named in the README.

## For you
Skip, since a data team usually has tracking built into its forge.
