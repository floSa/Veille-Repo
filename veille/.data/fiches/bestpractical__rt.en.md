# bestpractical/rt

> **Ticketing system** in Perl for organizations tracking requests, tasks and owners.

## The problem
Without a tracking tool, you no longer know who is handling what or what is done.
Requests received by email get lost.

## What it actually does
It tracks tickets by queues, with access rights, automations and an email gateway.
A Mason web interface and administration scripts complement the Perl core.
It relies on MySQL, MariaDB, Postgres or Oracle, with SQLite used for tests.

## How it is wired
```mermaid
flowchart TD
  ETC["etc/RT_Config.pm.in"] --> RT["lib/RT.pm"]
  RT --> LIB["lib/RT"]
  LIB --> HTML["share/html"]
  MAIL["bin/rt-mailgate"] --> LIB
  SBIN["sbin/"] --> LIB
  TAPI["t/api"] --> LIB
```

## Trying it
```bash
./configure
make testdeps
make fixdeps
make install
/opt/rt6/sbin/rt-server
```

## Cost and gotchas
Free, paid support and hosting from Best Practical. Requires Perl 5.26.3, a SQL database, a web server and cron jobs. Change the `root` / `password` account.

## What it is not
Not a one-click install: getting it running takes a while and queue configuration is mandatory.
It is not an ML experiment tracking tool.

## Alternatives
None cited in the README.

## For you
Watch it only if your team has to self-host request tracking; otherwise running a Perl stack is disproportionate.
