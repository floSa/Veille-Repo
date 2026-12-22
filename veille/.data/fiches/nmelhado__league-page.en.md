# nmelhado/league-page

> **SvelteKit site template for a Sleeper fantasy football league.**

## The problem
The Sleeper app offers no history and records page for your league.

## What it actually does
Queries the Sleeper API for standings, matchups, drafts, transactions and honours.
Adds manager profiles, a constitution and a blog through Contentful.
Is configured by editing `leagueInfo.js`.

## How it is wired
```mermaid
flowchart TD
  LI["leagueInfo.js"] --> HF["helperFunctions"]
  HF --> LD["leagueData.js"]
  LD --> ST["stores.js"]
  ST --> RT["src/routes"]
  AX["src/routes/api"] --> RT
  RT --> CP["src/lib composants"]
```

## Trying it
```bash
npm install
npm run dev
npm run docker-run
```

## Cost and gotchas
Free deployment on Vercel is advertised; the blog requires a Contentful account and keys.

## What it is not
Unofficial project, worthless outside Sleeper.
Not a predictive analytics tool.

## Alternatives
No alternative repository named in the README.

## For you
Skip: a sports site template, with no data contribution beyond calls to an API.
