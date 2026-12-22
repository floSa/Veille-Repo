# tronprotocol/java-tron

> Java implementation of the TRON blockchain node, for operators and developers.

## The problem
Taking part in the TRON network or querying it without depending on a hosted provider requires a full node.

## What it actually does
A FullNode that syncs the chain and exposes HTTP, gRPC and JSON-RPC.
Can produce blocks as a Super Representative with `--witness`.
Gradle modules: `actuator` executes transactions, `consensus` handles DPoS, `chainbase` handles storage.

## How it is wired
```mermaid
flowchart TD
  ST["start.sh"] --> FW["framework FullNode"]
  FW --> AC["actuator"]
  FW --> CO["consensus"]
  AC --> CB["chainbase"]
  CO --> CB
  CB --> PR["protocol"]
  PL["plugins Toolkit"] --> CB
```

## Trying it
```bash
git clone https://github.com/tronprotocol/java-tron.git
cd java-tron
git checkout -t origin/master
./gradlew clean build -x test
java -jar ./build/libs/FullNode.jar
```

## Cost and gotchas
JDK 8 on x86_64, JDK 17 on ARM64, Windows not supported. Mainnet: at least 16 GB of RAM and 200 GB of SSD, up to 4 TB recommended.

## What it is not
Neither a wallet nor a turnkey contract kit.
Exposing the APIs publicly without authentication or rate limiting is on you.

## Alternatives
- TronGrid: if hosted endpoints are enough.

## For you
Skip: heavy blockchain infrastructure, unrelated to a data or MLOps profile.
