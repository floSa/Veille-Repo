# chainflag/eth-faucet

> Web faucet distributing small amounts of Ether on test or private networks.

## The problem
Developers need test Ether. Manual transfers are tedious and exposed to abuse.

## What it actually does
Go binary with an embedded Svelte frontend, which signs and sends transactions from a private key or a keystore.
Limits requests per address and per IP, with hCaptcha.
The number of proxies is declared to prevent `X-Forwarded-For` spoofing.

## How it is wired
```mermaid
flowchart TD
  FS["web/src/Faucet.svelte"] --> EM["web/embed.go"]
  EM --> SV["internal/server/server.go"]
  CMD["cmd/server.go"] --> SV
  SV --> MW["server/middleware.go"]
  SV --> TX["chain/transaction.go"]
  TX --> KS["chain/keystore.go"]
```

## Trying it
```bash
docker run -d -p 8080:8080 -e WEB3_PROVIDER=rpc_endpoint -e PRIVATE_KEY=hex_private_key chainflag/eth-faucet:1.2.0
```

## Cost and gotchas
You need an RPC endpoint and a funded account. The private key is passed as an environment variable: never put real funds in it.

## What it is not
It is not a mainnet tool nor a wallet.

## Alternatives
No alternative named in the README.

## For you
Skip: a blockchain development tool, unrelated to data or AI.
