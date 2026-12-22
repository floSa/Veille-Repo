# apu52/METAVERSE

> **Collection of small front-end projects serving as a contribution playground for beginners.**

## The problem
Beginners look for somewhere to make their first pull requests.
They need small projects that are easy to modify.

## What it actually does
A static site lists the projects described in `projectData.json`, stored in `Projects/` (calculators, clocks, clones).
A Node backend processes the feedback form and sends emails.
The guide details the fork and PR flow.

## How it is wired
```mermaid
flowchart TD
  I["index.html"] --> D["projectData.json"]
  D --> P["Projects"]
  A["contact.html"] --> S["backend/server.js"]
  S --> C["backend/controllers"]
  C --> M["feedback.model.js"]
  C --> E["emailService.js"]
```

## Trying it
```bash
git clone https://github.com/apu52/METAVERSE.git
cd METAVERSE
npm install
npm start
docker build -t metaverse .
docker run -d -p 3000:80 --name metaverseee metaverse
```

## Cost and gotchas
Free (MIT). Do not commit `package.json` or use `git add .`.
Uneven quality, like any collection of contributions.

## What it is not
Despite the name, neither metaverse nor virtual reality.
It is not a reusable framework.

## Alternatives
None named in the README.

## For you
Skip: beginner web exercises, with no usable data or AI content.
