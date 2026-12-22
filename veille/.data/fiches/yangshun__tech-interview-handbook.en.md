# yangshun/tech-interview-handbook

> **Condensed guide** to preparing for technical interviews, from resume to negotiation.

## The problem
Busy engineers have no time to do hundreds of exercises, and non-algorithmic advice is scattered.

## What it actually does
Written content: coding preparation, best practices, algorithm cheat sheets by topic, resume and behavioral questions.
Published as a Docusaurus site (`apps/website`).
The monorepo also contains a Next.js "portal" application with Prisma and authentication, according to the file tree.

## How it is wired
```mermaid
flowchart TD
  website["apps/website"] --> blog["Blog Posts"]
  website --> pages["Content Pages"]
  ui["apps/portal components"] --> api["API Routes"]
  ui --> trpc["tRPC Endpoints"]
  api --> db[("Prisma")]
  trpc --> db
  api --> auth["NextAuth"]
```

## Trying it
No command documented in the README: you read the site.

## Cost and gotchas
The content is free, but the README promotes paid courses (AlgoMonster, Design Gurus).

## What it is not
The system design part is not done, and the front-end section has been moved elsewhere. Nothing specific to data or ML interviews.

## Alternatives
No alternative repository named in the README.

## For you
Of no interest as long as you are not interviewing, and even then it covers general software engineering rather than ML.
