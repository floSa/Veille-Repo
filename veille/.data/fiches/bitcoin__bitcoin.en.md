# bitcoin/bitcoin

> **Reference Bitcoin full node**, which validates blocks and transactions, with an optional wallet.

## The problem
Without a full node, you have to trust a third party to know what is valid on the network.

## What it actually does
It connects to the peer-to-peer network, downloads and fully validates the chain.
It includes an optionally compiled wallet and graphical interface, an RPC service and a command-line client.
The master branch is not guaranteed stable; releases are tagged.

## How it is wired
```mermaid
flowchart TD
  user(("Bitcoin user")) --> daemon["bitcoind.cpp"]
  daemon --> net["net_processing.cpp"]
  net --> valid["tx_verify.cpp"]
  valid --> chain[("chainstate.cpp")]
  chain --> blocks[("blockstorage.cpp")]
  user --> wallet["wallet"]
  user --> cli["bitcoin-cli.cpp"]
```

## Trying it
```bash
ctest
build/test/functional/test_runner.py
```
These commands run the tests after compilation; binaries are downloaded from bitcoincore.org.

## Cost and gotchas
Free. A full node downloads the whole chain, hence disk and bandwidth. A wallet mistake can cost money.

## What it is not
Not turnkey mining software or an exchange service. Translations do not go through pull requests.

## Alternatives
- bitcoin-core/gui: repository reserved for graphical interface development, same codebase.

## For you
Unrelated to data or AI: interesting as an example of a demanding review process, nothing to integrate.
