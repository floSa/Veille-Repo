# DefiLlama/chainlist

> Directory of blockchain networks and RPC endpoints, for wallet users.

## The problem
Adding a network to a wallet means hunting for reliable identifiers and RPC addresses.

## What it actually does
It lists chains and their RPCs on a Next.js site that adds them to the wallet.
The data comes from files in the constants folder.
Additions go through pull requests and a JSON file exposes the whole set.

## How it is wired
```mermaid
flowchart TD
  add["additionalChainRegistry"] --> gen["generate-json.js"]
  rpc["extraRpcs.js"] --> gen
  gen --> idx["pages/index.js"]
  idx --> list["components/RPCList"]
  list --> hook["useAddToNetwork.jsx"]
```

## Trying it
No documented command: the data is at https://chainlist.org/rpcs.json.

## Cost and gotchas
Free; the listed RPCs are provided by third parties, to be assessed before sending transactions to them.

## What it is not
Not an RPC provider, nor a guarantee that the addresses are reliable.

## Alternatives
None named in the README.

## For you
Skip it unless you analyse on-chain data, where the JSON file can serve as a chain reference.
