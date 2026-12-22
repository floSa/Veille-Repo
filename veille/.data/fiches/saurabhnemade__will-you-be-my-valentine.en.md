# saurabhnemade/will-you-be-my-valentine

> **Small React page** to ask someone to be your Valentine.

## The problem
You want to send a fun Valentine's Day request without coding a page yourself.

## What it actually does
`index.html` loads `main.tsx`, which mounts `App.tsx` where all the logic lives. Vite builds with Tailwind. The README also points to an online creator with customizable templates.

## How it is wired
```mermaid
flowchart TD
  html["index.html"] --> main["main.tsx"]
  main --> app["App.tsx"]
  app --> css["App.css"]
  vite["vite.config.ts"] --> postcss["postcss.config.js"]
  postcss --> tw["tailwind.config.js"]
```

## Trying it
```bash
npm install -g pnpm
pnpm i
pnpm run dev
```

## Cost and gotchas
Free, under MIT. Deployment goes through `pnpm run deploy`.

## What it is not
It is not the code of the online creator with subdomains: the repository contains the demo page.

## Alternatives
None named in the README.

## For you
Skip: a festive page with no technical content useful to a data profile.
