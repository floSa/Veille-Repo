# jaywcjlove/quick-rss

> macOS and iOS **RSS reader** with a local MCP server to query your subscriptions.

## The problem
Following many blogs scatters your monitoring, and AI assistants have no access to these feeds.

## What it actually does
Groups feeds and manages notifications.
Since v2.8.0, exposes subscriptions and articles to MCP clients such as Claude Desktop, Cursor or Grok.
The repository does not contain the application's code, only its documentation and published feeds.

## How it is wired
The diagram describes the publication of the feeds, not the application.
```mermaid
flowchart TD
  IS["docs/issue"] --> WK["feeds/rss"]
  WK --> FJ["feeds/feed.json"]
  FJ --> FX["feeds/feed.xml"]
  FJ --> OP["feeds/opml.xml"]
  FF["feed_favorites.md"] --> OP
```

## Trying it
```bash
grok mcp add --transport http quickrss "http://127.0.0.1:8745/mcp?token=<TOKEN>"
grok mcp doctor quickrss
```

## Cost and gotchas
macOS 14 or iOS 17 minimum. Pricing is not documented in the README. The MCP token should only be given to trusted clients.

## What it is not
Not verifiable open source software: the code is not there. The MCP server only accesses data present in the application.

## Alternatives
None named in the README.

## For you
Watch: the MCP over your feeds can feed assisted monitoring, but the code remains closed.
