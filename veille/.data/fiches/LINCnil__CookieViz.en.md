# LINCnil/CookieViz

> **Visualises cookies and exchanges with third parties while you browse, for the curious.**

## The problem
You cannot see which actors a site sends information to.
Trackers remain invisible in use.

## What it actually does
A desktop browser that observes requests to remote servers.
`analyses/` classifies them in a database and `visualization/` draws them as a graph or a voronoi diagram.
Published by the LINC laboratory of the CNIL, interface in several languages.

## How it is wired
```mermaid
flowchart TD
  UI["browser.html"] --> BR["core/browser.js"]
  BR --> VI["core/visit.js"]
  VI --> REQ["analyses/requests.mjs"]
  REQ --> DB["core/database.js"]
  DB --> GR["visualization/graph.js"]
  DB --> VO["visualization/voronoi.js"]
```

## Trying it
```bash
git clone https://github.com/LINCnil/CookieViz
npm install
npm run start
npm run dist
```

## Cost and gotchas
Free, with Node and git. No push since late 2022: the dependencies are likely outdated.

## What it is not
It is not a tracker blocker: it shows them.
The README states GPLv3, but GitHub does not identify the licence.

## Alternatives
None cited in the README.

## For you
Skip for production: an unmaintained educational tool, possibly useful to illustrate a privacy topic.
