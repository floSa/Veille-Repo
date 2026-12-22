# koush/vysor.io

> **Website** of Vysor, the app that displays and controls a phone from a computer.

## The problem
Operating a phone from your desk, showing it in a demo or testing it remotely is awkward without screen mirroring.

## What it actually does
The repository holds a static site: home page, downloads per system, manual, purchase and privacy. Scripts detect the local protocol to launch the app. The Vysor app itself mirrors screen and audio for Android, and for iOS depending on the platform; its code does not appear in the diagram.

## How it is wired
```mermaid
flowchart TD
  A["index.html"] --> B["download/index.html"]
  A --> C["purchase/index.html"]
  C --> D["purchase-complete/index.html"]
  B --> E["install.js"]
  B --> F["protocolcheck.js"]
  G["_redirects"] --> A
```

## Trying it
No documented command: the README only gives download links (Windows, Mac, Linux, browser, Android).

## Cost and gotchas
The site has purchase pages, but the price is not documented. The Linux `deb` package does not update itself without the apt repository, and iOS control on Windows or Linux requires a dongle.

## What it is not
It is not the app's source code: it is its showcase. With no declared license, no reuse is permitted by default.

## Alternatives
None cited in the README.

## For you
Skip it: a promotional site with no license offers neither code to reuse nor technique useful to a data profile.
