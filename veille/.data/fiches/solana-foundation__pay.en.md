# solana-foundation/pay

> **Command-line client** that settles HTTP 402 responses in stablecoins, for humans and AI agents.

## The problem
A pay-per-request API forces an agent to handle payment protocol, signing and retry.
Entrusting it with a private key or an overall credit line is risky.

## What it actually does
`pay` wraps `curl`, `claude` or `codex`: on a 402, it detects MPP or x402, prepares the transaction on Solana, asks the local wallet for authorisation (Touch ID, Windows Hello, GNOME Keyring) then replays the request.
It ships an MCP server with caps and allowed origins, a paid gateway and a local web debugger.

## How it is wired
```mermaid
flowchart TD
  A2["skills pay SKILL.md"] --> A1["agent-plugins pay"]
  A1 --> R1["rust crates CLI et passerelle"]
  T1["typescript packages"] --> R1
  R1 --> W3["web-ui api"]
  W3 --> W1["web-ui App.tsx debugger"]
```

## Trying it
```bash
npm install -g @solana/pay
pay setup
pay --sandbox curl https://debugger.pay.sh/mpp/quote/AAPL
pay mcp --allow-origin https://api.example.com --allow-network mainnet --max-payment '$1.00'
```

## Cost and gotchas
The tool is free software, but each paid call debits real stablecoins on mainnet; you need a wallet.
For an unsupervised agent, permissions must be configured beforehand.

## What it is not
It is not a way to pay any API: the server has to answer 402 in MPP or x402.
Stateful MPP sessions and subscriptions fail when a permission policy is active.

## Alternatives
Not documented: the README names no competitor.

## For you
Watch for agents that buy API calls: the idea of a policy cap is sound, but the paid catalogue and the use of stablecoins still need checking.
