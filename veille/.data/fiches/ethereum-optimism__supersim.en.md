# ethereum-optimism/supersim

> **Local simulator** of the Superchain (one L1, several OP Stack L2s), for contract developers.

## The problem
Testing cross-chain messages requires starting several nodes, system contracts and relayers by hand.

## What it actually does
Starts several anvil nodes with the OP Stack contracts predeployed and mock ERC20 contracts.
Can fork remote chains (op, base, zora).
Simulates L1 to L2 deposits and messages between L2s.
The orchestrator drives anvil, the interop module relays messages.

## How it is wired
```mermaid
flowchart TD
  A["cmd/main.go"] --> B["config/cli.go"]
  B --> C["supersim.go"]
  C --> D["orchestrator/orchestrator.go"]
  D --> E["anvil/anvil.go"]
  D --> F["opsimulator/opsimulator.go"]
  F --> G["interop : relayer.go"]
```

## Trying it
```bash
brew install ethereum-optimism/tap/supersim
supersim
supersim fork --chains=op,base,zora
```

## Cost and gotchas
Free. `anvil` (Foundry) must be installed beforehand.
On a fork, the interop contracts require the `--interop.enabled` flag.

## What it is not
It is not a public test network or a production tool.
It only covers the OP Stack ecosystem.

## Alternatives
None named in the README.

## For you
Skip it for a data and AI profile, since it is a blockchain development tool unrelated to those jobs.
