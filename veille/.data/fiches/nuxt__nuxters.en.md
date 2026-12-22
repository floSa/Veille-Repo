# nuxt/nuxters

> **Collects GitHub contributions to Nuxt and publishes a ranking as JSON files.**

## The problem
Contributions to the Nuxt ecosystem are scattered across repositories and translations.
Recognising them by hand is not sustainable.

## What it actually does
`collect-contributors.ts` aggregates PRs, issues, comments and translations.
Contributions to the main repository count double; a `core` object explains the score.
Writes one JSON per period and `profiles.json` into `public/`, refreshed nightly.

## How it is wired
```mermaid
flowchart TD
  P["package.json"] --> A["collect-contributors.ts"]
  A --> B["utils/countries.ts"]
  A --> C["utils/translations.ts"]
  A --> D["public/contributors.json"]
  A --> G["public/profiles.json"]
  D --> H["vercel.json"]
```

## Trying it
```bash
pnpm install
pnpm collect:contributors
COLLECT_REPOS=nuxt/docs,nuxt/nuxters CONTRIBUTORS_OUTPUT_DIR=/tmp/nuxters pnpm collect:contributors
```

## Cost and gotchas
A read-only GitHub token (`NUXT_GITHUB_TOKEN`) is required, and the API has a quota.
Profiles publish names, social accounts and countries: handle with care.

## What it is not
Not the ranking site, which lives at nuxt.com/nuxters.
The old Vercel site only redirects and serves the JSON files.

## Alternatives
None named in the README.

## For you
Skip: specific to Nuxt, but the explainable score can inspire an internal contribution dashboard.
