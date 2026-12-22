# Dolibarr/dolibarr-community-modules

> **Community modules** for the Dolibarr ERP, including electronic invoicing.

## The problem
Needs such as electronic invoicing or payments are not all in the Dolibarr core.

## What it actually does
One folder per module (einvoicing, stancer, helloasso, dolisecure), each with its `index.yaml`, gathered into a catalogue that Dolibarr downloads. einvoicing delegates formats and platforms to dedicated managers.

## How it is wired
```mermaid
flowchart TD
  MOD["modEInvoicing.class.php"] --> PROT["ProtocolManager.class.php"]
  MOD --> PDP["PDPProviderManager.class.php"]
  EI["einvoicing/index.yaml"] --> IDX["index.yaml"]
  ST["stancer"] --> IDX
  HA["helloasso"] --> IDX
```

## Trying it
No documented command.

## Cost and gotchas
Free, but you need a Dolibarr instance; some modules rely on external platforms with undocumented terms.

## What it is not
It is not Dolibarr itself, and the README is empty: quality and maturity to be checked module by module.

## Alternatives
No alternative named in the README.

## For you
Skip unless you operate a Dolibarr: no link with data, AI or MLOps.
