# iancoleman/bip39

> **Converter of BIP39 phrases** into addresses and keys, in the browser, for cryptocurrency users.

## The problem
Recovering the addresses and keys derived from a mnemonic phrase requires mastering derivation paths.

## What it actually does
Enter or generate a phrase, apply a derivation path and list the addresses and keys.
Works entirely in the browser.
`compile.py` produces a self-contained HTML file usable offline.

## How it is wired
```mermaid
flowchart TD
  HTML["src/index.html"] --> IDX["src/js/index.js"]
  IDX --> JSB["src/js/jsbip39.js"]
  IDX --> ENT["src/js/entropy.js"]
  IDX --> COMB["libs/combined/index.js"]
  COMB --> BTC["bitcoinjs-lib.js"]
  COMP["compile.py"] --> STAND["bip39-standalone.html"]
```

## Trying it
```bash
python compile.py
python -m http.server
jasmine spec/tests.js
```

## Cost and gotchas
Free. A real phrase typed into the online version exposes the funds: use the self-contained offline version.
Last push in April 2024, 228 open issues.

## What it is not
Not a wallet: it neither signs nor sends transactions.
It displays private keys in clear text.

## Alternatives
No alternative named in the README.

## For you
Skip: cryptocurrency tool unrelated to data or AI.
