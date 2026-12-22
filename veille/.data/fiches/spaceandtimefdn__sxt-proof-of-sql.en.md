# spaceandtimefdn/sxt-proof-of-sql

> **Library of cryptographic proofs** attesting that the result of a SQL query is correct.

## The problem
A SQL result computed by a third party cannot be verified without redoing the computation.

## What it actually does
`crates/proof-of-sql` generates the proofs, the planner translates SQL into plans.
Solidity contracts verify the proofs on a blockchain.
The README is limited to a link to the crate's one.

## How it is wired
```mermaid
flowchart TD
  pl["proof-of-sql-planner"] --> core["crates/proof-of-sql"]
  bench["proof-of-sql-benches"] --> core
  core --> sol["solidity/src"]
  pre["solidity/preprocessor"] --> sol
  tau["powers-of-tau-util"] --> core
```

## Trying it
No command documented in the README.

## Cost and gotchas
Rust build. Licence not identified by GitHub: read it before any use.

## What it is not
It is not a database or a complete SQL engine.
SQL coverage, performance and verification cost are not documented here.

## Alternatives
None named in the README.

## For you
Watch out of curiosity for verifiable computation over data; the material provided does not allow considering a use.
