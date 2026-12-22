# apu52/Travel_Website

> **Travel showcase website** in HTML, CSS and JavaScript, a vehicle for open source contributions.

## The problem
Beginners look for a simple project to practise pull requests on. This site serves as their training ground.

## What it actually does
Static pages present destinations, packages, gallery, contact and login, with a service worker for offline use. A small Node backend exposes authentication and trip routes. Most of the README explains how to contribute.

## How it is wired
```mermaid
flowchart TD
  index["index.html"] --> packs["packages.html"]
  packs --> pay["payment.html"]
  login["login/script.js"] --> routes["routes/v1"]
  server["backend/src/index.js"] --> routes
  routes --> ctrl["controllers"]
  ctrl --> models["models"]
```

## Trying it
```bash
git clone https://github.com/<your-github-username>/Travel_Website
cd Travel_Website
```

## Cost and gotchas
Free, under MIT. No procedure for launching the backend is documented.

## What it is not
It is not a usable booking platform: login and payment security is not documented.

## Alternatives
None named in the README.

## For you
Skip: a web contribution exercise, with nothing to reuse for data or AI.
