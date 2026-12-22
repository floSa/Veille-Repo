# Polymarket/polymarket-cli

> **Rust CLI to browse and trade on Polymarket prediction markets, scripting included.**

## The problem
Querying the markets and placing orders means wiring up APIs and on-chain contracts.
Scripts and agents want a simple JSON output.

## What it actually does
It lists markets, events, order books and price history without a wallet.
With a private key: orders, contract approvals, token operations and cross-chain bridging.
Table or JSON output, interactive shell.

## How it is wired
```mermaid
flowchart TD
  main["src/main.rs"] --> conf["src/config.rs"]
  main --> cmd["commands/mod.rs"]
  cmd --> mk["markets.rs"]
  cmd --> clob["clob.rs"]
  clob --> auth["src/auth.rs"]
  mk --> out["output/mod.rs"]
  clob --> out
```

## Trying it
```bash
brew tap Polymarket/polymarket-cli https://github.com/Polymarket/polymarket-cli
brew install polymarket
polymarket markets list --limit 5
polymarket -o json markets list --limit 3
```

## Cost and gotchas
Orders commit real money and on-chain operations cost gas in MATIC.
The private key is stored in plain text in `~/.config/polymarket/config.json`.

## What it is not
It is not stable software: the publisher calls it experimental.
It is not a trading bot; access may be geoblocked.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it in read-only mode: the prices in JSON are a usable dataset of collective probabilities, without giving a key to an agent.
