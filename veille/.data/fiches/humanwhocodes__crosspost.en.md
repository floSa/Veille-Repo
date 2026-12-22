# humanwhocodes/crosspost

> JavaScript utility posting a message to several social networks, via API, CLI or MCP.

## The problem
Posting the same announcement on each network is repetitive, and each has its own API and authentication.

## What it actually does
A `Client` class sends to the Bluesky, Mastodon, Twitter, LinkedIn, Discord, Telegram, Dev.to, Slack and Nostr strategies.
Accepts up to four images and an abort signal.
The CLI fits into CI; the `--mcp` mode exposes the chosen services to an agent.

## How it is wired
```mermaid
flowchart TD
  CLI["bin.js"] --> CL["client.js"]
  MCP["mcp-server.js"] --> CL
  CL --> BS["bluesky.js"]
  CL --> MA["mastodon.js"]
  CL --> TW["twitter.js"]
  BS --> FA["bluesky-facets.js"]
  BS --> OPT["options.js"]
```

## Trying it
```bash
npm install @humanwhocodes/crosspost
npx @humanwhocodes/crosspost -t -m -b "Check out this beach!"
npx @humanwhocodes/crosspost --mcp -t -m -b
```

## Cost and gotchas
Credentials to create for each network; the LinkedIn token expires after two months. Nostr requires Node.js 22 or higher, with a 280-character limit and no images.

## What it is not
Neither a scheduler nor an audience analytics tool. A connected agent really publishes: to be supervised.

## Alternatives
No alternative named in the README.

## For you
Watch: handy for announcing releases from CI, or as a compact example of an MCP server with real-world effects.
