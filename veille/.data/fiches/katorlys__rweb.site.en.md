# katorlys/rweb.site

> **Free subdomains** under rweb.site, obtained by pull request, for open source sites and projects.

## The problem
Paying for a domain name for a small, uncertain project is not always justified.

## What it actually does
You add a CNAME entry in `records.json` then open a pull request.
Merging is announced within three days, DNS active in 1 to 10 minutes.
`.mergify.yml` automates the merge. Only CNAME records are accepted.
The domain is secured for ten years, with renewal planned.

## How it is wired
```mermaid
flowchart TD
  A["README.md"] --> D["records.json"]
  B["Terms-of-Service.md"] --> D
  F[".mergify.yml"] --> D
  D --> E["CNAME"]
  E --> G["index.html"]
```

## Trying it
No command: star the repo, fork it, add `"xxx": "your-site.vercel.app"` to `records.json`, open a pull request.

## Cost and gotchas
Free, GitHub account required. From the second subdomain on, the project must have at least 5 stars.
Continuity depends on a single individual and on DNS offered by Gcore.

## What it is not
Not hosting: only a DNS redirect.
No guarantee against removal in case of a breach of the terms.

## Alternatives
- github.io: free subdomain provided with GitHub Pages, cited by the author.

## For you
Keep an eye on it: handy for a demo or a personal project, to be avoided for any service that matters.
