# js-org/js.org

> **Free .js.org subdomains** for projects tied to the JavaScript ecosystem.

## The problem
A project hosted on GitHub Pages has a long address, and a domain costs money.

## What it actually does
Assigns a subdomain through a pull request adding a line to the repository's DNS registry.
Works with GitHub Pages or any host accepting a CNAME.
Goes live within about 24 hours.

## How it is wired
```mermaid
flowchart TD
  A["README.md"] --> J["Pull request"]
  J --> D["cnames_active.js"]
  J --> E["ns_active.js"]
  F["records_restricted.js"] --> D
```

## Trying it
No command: add a CNAME file to your site then open a pull request.

## Cost and gotchas
Free, under terms of use; you need a GitHub account.
A request may be refused or need changes.

## What it is not
Not for portfolios, personal pages or empty pages.
Using JavaScript is not enough to be eligible.

## Alternatives
not documented in the README.

## For you
Skip: reserved for the JavaScript ecosystem, unlikely for a Python or ML project.
