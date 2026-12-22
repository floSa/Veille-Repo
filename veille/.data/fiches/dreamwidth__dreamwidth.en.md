# dreamwidth/dreamwidth

> **Community blogging platform in Perl, derived from LiveJournal.**

## The problem
Hosting a community of journals requires a complete platform.
The README does not detail the need.

## What it actually does
A Perl web application served by Plack.
Requests go through the `DW` and `LJ` modules then the `views/` templates.
Workers handle asynchronous tasks.

## How it is wired
```mermaid
flowchart TD
  AP["app.psgi"] --> DW["cgi-bin/DW/"]
  DW --> LJ["cgi-bin/LJ/"]
  DW --> VW["views/"]
  VW --> SC["schemes/"]
  WK["bin/worker/"] --> LJ
  ET["etc/docker/"] --> AP
```

## Trying it
No command documented in the README.

## Cost and gotchas
Perl and several server components to operate. The README announces a GPL license, not identified by GitHub.

## What it is not
It is not a blog engine that is easy to install.
The self-hosted configuration targets small installations.

## Alternatives
None cited in the README.

## For you
Skip it: an old Perl stack and a use unrelated to data or MLOps.
