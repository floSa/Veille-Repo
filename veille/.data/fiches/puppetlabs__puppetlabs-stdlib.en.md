# puppetlabs/puppetlabs-stdlib

> **Puppet standard library** of functions and types, for module authors.

## The problem
Without a common base, each Puppet module rewrites the same validations and functions.

## What it actually does
Adds stages, facts, functions, defined types, data types and providers, including `file_line`.
Most are loaded automatically; `include stdlib` declares the stage and management classes.
The `Stdlib::*` aliases validate paths, URLs, IP addresses, ports and object storage URIs.

## How it is wired
```mermaid
flowchart TD
  M1["manifests/init.pp"] --> M2["manifests/stages.pp"]
  M1 --> M3["manifests/manage.pp"]
  DT["data/common.yaml"] --> M3
  T2["type/file_line.rb"] --> T3["provider/file_line/ruby.rb"]
  FA["lib/facter"] --> F1["lib/puppet/functions/stdlib"]
  F1 --> SP["spec/"]
```

## Trying it
```bash
# dans un manifeste Puppet
# node default { include stdlib }
```

## Cost and gotchas
You need a Puppet infrastructure (Ruby). Puppet Enterprise has no longer included it since 3.7.
Declare the dependency in `metadata.json`.

## What it is not
Not a configuration tool on its own.
The old `Stdlib::Ipv4`, `Ipv6` and `Ip_address` types are gone.

## Alternatives
None named in the README.

## For you
Skip: useful only if your infrastructure is driven by Puppet, which is rare in recent MLOps.
