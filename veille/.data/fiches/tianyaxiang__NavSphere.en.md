# tianyaxiang/NavSphere

> Manageable **link and video portal** whose data lives in a GitHub repository.

## The problem
Scattered bookmarks and videos are hard to organize and share.

## What it actually does
Next.js application with a public page and a back office for categories, sites and Bilibili or YouTube videos.
The data are JSON files read and written in GitHub.
Sign-in goes through GitHub OAuth.

## How it is wired
```mermaid
flowchart TD
  AD["src/app/admin"] --> AN["api/navigation/route.ts"]
  AD --> AV["api/videos/route.ts"]
  AN --> GH["src/lib/github.ts"]
  AV --> GH
  GH --> NJ["navigation.json"]
  GH --> VJ["videos.json"]
  AU["api/auth"] --> AC["auth.ts"]
```

## Trying it
```bash
git clone https://github.com/tianyaxiang/NavSphere.git
cd NavSphere
pnpm install
cp .env.example .env.local
pnpm dev
```

## Cost and gotchas
Node 20, a GitHub OAuth application and a token to create. Hosting on Cloudflare, Vercel or Docker.
Restrict the token's permissions.

## What it is not
It is not a database: everything rests on GitHub.
It is not a video host.

## Alternatives
None named in the README.

## For you
Skip it, since it is a bookmarks portal that brings nothing to data or MLOps work.
