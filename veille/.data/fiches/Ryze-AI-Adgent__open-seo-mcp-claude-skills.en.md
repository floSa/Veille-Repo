# Ryze-AI-Adgent/open-seo-mcp-claude-skills

> Eight SEO skills for Claude, which use Search Console and GA4 through an MCP connector hosted by Ryze.

## The problem
SEO audits rely on scraping estimates, or on expensive third-party tools, rather than on your actual rankings and traffic.

## What it actually does
Eight Markdown skills: site audit, keyword research, rank tracking, competitor gap, backlinks, AI visibility, content brief, SEO versus ads. They work on their own on Search Console exports. With Ryze's MCP connector, they read Search Console, GA4 and Google Ads, as well as DataForSEO for competitors.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  C["Claude"] --> SK["Skills seo-audit, keyword-research..."]
  SK --> MCP["Connecteur MCP Ryze"]
  MCP --> GSC["Search Console et GA4"]
  MCP --> ADS["Google Ads"]
  MCP --> DFS["DataForSEO"]
```

## Trying it
```bash
claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp
claude plugin marketplace add Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills
claude plugin install open-seo-mcp-skills@ryze-open-seo
```

## Cost and gotchas
Skills are MIT-licensed, but live tools require a Ryze plan or trial. Your Google (and advertising) accounts go through a third-party service.

## What it is not
Not a fully free or standalone tool: the README promotes the repo, but its value depends on the publisher's paid service. The comparison tables are the publisher's own.

## Alternatives
No alternative named in the README (it cites Ahrefs and Semrush as connectable sources, not as repos).

## For you
Ignore: little related to AI, and the real value goes through a paid SaaS that reads your Google data.
