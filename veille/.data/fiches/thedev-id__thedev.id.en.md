# thedev-id/thedev.id

> Free subdomain **service** for developers' static sites.

## The problem
A GitHub Pages site has no personal address without buying a domain.

## What it actually does
You add your subdomain to `subdomains.json` through a pull request; a CNAME record then points to your page.

## How it is wired
```mermaid
flowchart TD
  C["contributeur"] --> PR["pull request"]
  PR --> J["subdomains.json"]
  PK["package.json tri"] --> J
  J --> D["enregistrement CNAME"]
  D --> G["GitHub Pages"]
```

## Trying it
```bash
npm install
npm run sort
```

## Cost and gotchas
Requires a GitHub account and a star. 448 open issues and over a year without a push: requests may well wait.

## What it is not
Neither a host nor a domain name of your own: it can disappear.

## Alternatives
is-a.dev: similar service cited.
js.org: for JavaScript projects.
Open Domains: another service cited.

## For you
Skip it: a slowed-down repository, better to use an active alternative or your own domain.
