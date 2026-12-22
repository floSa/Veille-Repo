# ReVanced/revanced-website

> **Code of the ReVanced showcase site**, in Svelte, fed by the project's API.

## The problem
The ReVanced project needs a public page for its patches, its contributors and its application.

## What it actually does
Displays contributors, the list of official patches, donation options, announcements and the ReVanced Manager download.
The data comes from the ReVanced API; deployment on Cloudflare according to the architecture.

## How it is wired
```mermaid
flowchart TD
  HOME["+page.svelte"] --> ORG["organisms"]
  DL["download/+page.server.ts"] --> API["lib/api"]
  API --> STO["lib/stores"]
  STO --> ORG
  ORG --> MOL["molecules"]
  MOL --> ATOM["atoms"]
```

## Trying it
```bash
git clone git@github.com:ReVanced/revanced-website.git
npm i
npm run dev
npm run build
```

## Cost and gotchas
Free; Node.js and Git required, plus a `.env` file copied from `.env.example`.

## What it is not
Not the tool that modifies applications: only the website.
Of little use outside the ReVanced project.

## Alternatives
- None cited in the README.

## For you
Skip: the site of a third-party project, at best an example of SvelteKit organized in atomic components.
