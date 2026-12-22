# QuipNetwork/hashsigs-rs

> Post-quantum **hash-based signatures** in Rust, for EVM and Solana wallets.

## The problem
Classic blockchain signatures would not withstand a quantum computer, and hash-based signatures are expensive to verify.

## What it actually does
Implements SHRINCS: a stateful path, cheap and limited, and a stateless path for recovery.
Serves as the reference signer for a Solidity verifier.
Provides a Solana verification program and WASM and Python bindings.
Publishes sizes, timings and gas costs per profile.

## How it is wired
```mermaid
flowchart TD
  ts["ts/src/api.ts"] --> wasm["src/wasm"]
  wasm --> shr["src/shrincs"]
  py["py/src/lib.rs"] --> shr
  shr --> ux["shrincs/uxmss.rs"]
  shr --> spc["src/sphincs_plus_c"]
  ux --> wots["src/wots_c"]
  spc --> wots
```

## Trying it
```bash
cargo build --release
cargo test
./bin/build-wasm.sh
```

## Cost and gotchas
Rust required. The stateful path requires tracking consumed leaves; reusing them would break security, and that tracking falls to the integrator.
The 128s profile takes several minutes to sign. AGPL-3.0.

## What it is not
The Python API is still under construction; WOTS+ is declared obsolete.
The q20 budget is still awaiting a security analysis. No audit cited in the README.

## Alternatives
- hashsigs-solidity: the associated Solidity verifier, a complement rather than a substitute.

## For you
Skip: blockchain cryptography, outside the data, AI and MLOps field.
