# leokhoa/laragon

> Portable **development environment** on Windows for PHP, Node.js and Python.

## The problem
Installing and configuring Apache, Nginx and databases by hand on Windows takes time and clutters the system.

## What it actually does
`laragon.exe` orchestrates the services listed in a Procfile, without Windows services.
Generates Nginx and Apache configurations from templates and serves projects with `.test` URLs.
Language and database versions are added by unzipping into the `bin` folder.

## How it is wired
```mermaid
flowchart TD
  exe["laragon.exe"] --> proc["usr/Procfile"]
  exe --> ini["usr/laragon.ini"]
  exe --> tpl["bin/laragon/tpl"]
  tpl --> nginx["etc/nginx"]
  tpl --> apache["etc/apache2"]
  tpl --> sites["usr/sites.conf"]
```

## Trying it
No documented command: the README says to download the latest version and follow the installer.

## Cost and gotchas
Since version 7.x, a license is required. Windows only.

## What it is not
It is not an open project: the repository shows no license.
Nor is it a substitute for containers to reproduce a Linux production.

## Alternatives
None named in the README.

## For you
Skip it: a paid web tool on Windows, while Docker covers the reproducibility of a data project better.
