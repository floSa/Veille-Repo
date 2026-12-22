# unraid/webgui

> **Web interface** for administering the Unraid system, for its users and contributors.

## The problem
An Unraid server is managed from the browser, and the code of that interface must be fixable.

## What it actually does
The emhttp, etc, sbin and src folders are extracted into `/usr/local/` when a release is built.
PHP pages and plugins send commands via `sbin/emcmd` to the emhttp daemon.
The `etc/rc.d` scripts start the services.

## How it is wired
```mermaid
flowchart TD
  A["etc/rc.d/"] --> B["sbin/emhttp et sbin/emcmd"]
  B --> C["emhttp/ pages PHP"]
  D["emhttp/auth-request.php"] --> C
  C --> E["emhttp/plugins/"]
  E --> B
  F["tests/"] --> C
```

## Trying it
No command documented: you clone the repository, copy the changes to your server and test before the pull request.

## Cost and gotchas
You need an Unraid server, a commercial system. No license declared.
The README warns of a high barrier to entry and of the reverse engineering required.

## What it is not
It is not an application installable on its own.
The code has grown over the years and remains poorly documented.

## Alternatives
None named in the README.

## For you
Skip unless you host your lab on Unraid and want to fix its PHP interface.
