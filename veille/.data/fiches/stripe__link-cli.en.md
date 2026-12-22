# stripe/link-cli

> **Command line and MCP server** letting an agent pay through a Link wallet.

## The problem
Giving your real card to an agent that shops online is risky.

## What it actually does
The agent creates a spend request, the user approves it in Link, then it gets a virtual card or a payment token. It also reads authorised transactions and balances. SDKs and an identity module complete the set.

## How it is wired
```mermaid
flowchart TD
  CL["src/cli.tsx"] --> SR["commands/spend-request"]
  CL --> AU["auth/session.ts"]
  CL --> SV["serve/index.ts"]
  SR --> SK["sdk/src/client.ts"]
  SK --> RS["resources/spend-request.ts"]
  EV["integrations/mastra"] --> SK
```

## Trying it
```bash
npm i -g @stripe/link-cli
npx skills add stripe/link-cli
link-cli auth login
link-cli spend-request create --schema
link-cli serve
```

## Cost and gotchas
US and Canadian Link accounts only; amount capped at the equivalent of 500 USD per request. Pricing is not documented here. Do not expose `serve` outside the machine.

## What it is not
Not a payment gateway for your sales. Card data can leak into agent logs without `--output-file`.

## Alternatives
None mentioned in the README.

## For you
Watch as a model of an agent with human approval and limited-use credentials, but unavailable from France.
