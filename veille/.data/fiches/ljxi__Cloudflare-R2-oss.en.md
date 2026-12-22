# ljxi/Cloudflare-R2-oss

> **Online drive on Cloudflare R2 and Pages, with per-folder permissions.**

## The problem
An R2 bucket offers no sharing interface with accounts and permissions.
Writing your own takes time.

## What it actually does
A static page calls Cloudflare Pages functions that read and write in the bucket.
Accounts and their authorised folders are defined as environment variables, with guest access.
It is a modified Chinese version of FlareDrive.

## How it is wired
```mermaid
flowchart TD
  IDX["index.html"] --> CH["api/children"]
  IDX --> WI["api/write/items"]
  WI --> AU["utils/auth.ts"]
  CH --> BU["utils/bucket.ts"]
  RAW["functions/raw"] --> BU
```

## Trying it
No documented command: fork, create an R2 bucket, connect Cloudflare Pages, set `PUBURL` and the accounts, bind the bucket as `BUCKET`.

## Cost and gotchas
Cloudflare account required, R2 billing beyond the free tier is on you.
Passwords in variable names and a public bucket; one comma too many opens every folder.

## What it is not
Not secure private storage.
No licence, and the repository has had no update for more than a year.

## Alternatives
longern/FlareDrive: the original project this one derives from.

## For you
Skip it: with no licence and fragile authentication, better not to store data in it.
