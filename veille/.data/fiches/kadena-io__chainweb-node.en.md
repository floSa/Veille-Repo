# kadena-io/chainweb-node

> **Node of the Kadena blockchain** with parallelised proof of work, now shut down.

## The problem
Taking part in the Kadena network required a node that synchronises the chains and executes Pact contracts.

## What it actually does
`ChainwebNode.hs` starts, then `Chainweb.hs` assembles the peer-to-peer network, cuts, miner and mempool.
Transactions are executed by PactService and persisted in RocksDB.
Exposes a service API on port 1848.
Mainnet stopped producing blocks on 2025-11-15.

## How it is wired
```mermaid
flowchart TD
  A["ChainwebNode.hs"] --> B["Chainweb.hs"]
  B --> C["CutDB.hs"]
  B --> D["Miner/Coordinator.hs"]
  D --> E["Mempool/InMem.hs"]
  D --> F["PactService.hs"]
  C --> G["BlockHeaderDB.hs"]
  G --> H["RocksDB.hs"]
```

## Trying it
```bash
docker run -d -p 443:443 -v chainweb-db:target=/root/.local/share/chainweb-node/mainnet01/0/ kadena/chainweb-node
chainweb-node --print-config > config.yaml
```

## Cost and gotchas
2 cores, 4 GB of RAM and 250 GB of disk at minimum, with a public IP.
Mining required an ASIC.

## What it is not
It is no longer an active network: mainnet is stopped and the repository is archived.

## Alternatives
None named in the README.

## For you
Skip it, since the chain is shut down; the only interest is reading a distributed system written in Haskell.
