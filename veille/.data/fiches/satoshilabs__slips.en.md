# satoshilabs/slips

> SatoshiLabs **technical specifications** on key derivation and wallets.

## The problem
Some wallet decisions fall outside the scope of the BIPs and must be documented to remain compatible.

## What it actually does
One markdown file per proposal, with its status: SLIP-0010 (key derivation), SLIP-0039 (Shamir secret sharing), SLIP-0044 (coin type registry), among others.
Scripts check test vectors and registries.

## How it is wired
```mermaid
flowchart TD
  R["README.md : index"] --> A["slip-0010.md"]
  R --> B["slip-0044.md"]
  A --> T["test.py"]
  A --> C["slip-0021.md"]
  S["slip-0039.md"] --> W["wordlist.txt"]
  K["check_slip44.py"] --> B
```

## Trying it
No command documented.

## Cost and gotchas
Free, under CC BY-SA 4.0. Several SLIPs are still drafts: check the status before implementing.

## What it is not
It is neither a cryptographic library nor a wallet.

## Alternatives
- Bitcoin's BIPs: for matters strictly related to Bitcoin, according to the README.

## For you
Skip, unless you work on wallets; SLIP-0039's Shamir scheme is still a good read on secret sharing.
