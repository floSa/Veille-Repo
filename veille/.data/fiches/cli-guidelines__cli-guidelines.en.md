# cli-guidelines/cli-guidelines

> Open guide to designing command-line tools, for those who write them.

## The problem
CLIs written on the fly have inconsistent options, obscure errors and output that cannot be chained.

## What it actually does
It takes up the UNIX principles and updates them into design recommendations. The guide is read on clig.dev. This repository is its source: a Markdown file turned into a site by Hugo and published on Cloudflare Workers. A text version is served at `/llms.txt`.

## How it is wired
```mermaid
flowchart TD
  MD["content/_index.md"] --> IX["layouts/index.html"]
  MD --> LL["layouts/index.llmstxt.txt"]
  HG["hugo.toml"] --> BA["baseof.html"]
  BA --> IX
  WR["wrangler.toml"] --> BS["build.sh"]
  BS --> HG
```

## Trying it
Nothing to install to read it. The only command in the README concerns deploying the site:
```bash
CLOUDFLARE_API_TOKEN=... ./scripts/cloudflare-transform-rule.sh
```

## Cost and gotchas
Free. CC-BY-SA license: any reuse of the text requires attribution and share-alike.

## What it is not
It is neither a library nor a linter. Nothing automatically checks that your tool follows the recommendations.

## Alternatives
None named in the README.

## For you
Adopt as a reference: training scripts and pipeline tools are CLIs, and the `llms.txt` can be given directly to an agent.
