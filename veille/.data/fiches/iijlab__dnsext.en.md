# iijlab/dnsext

> **DNS libraries in Haskell** with a recursive resolver, an authoritative server and query tools.

## The problem
Writing or studying a DNS server requires covering transports, DNSSEC and resolution.

## What it actually does
The bowline server relies on iterative resolution and the authoritative server.
UDP, TCP, DoH and DoQ transports; DNSSEC validation; SVCB records.
`dug` query tool.

## How it is wired
```mermaid
flowchart TD
B["dnsext-bowline"] --> IT["dnsext-iterative"]
B --> AU["dnsext-auth"]
IT --> DO["dnsext-do53"]
IT --> SEC["dnsext-dnssec"]
DOX["dnsext-dox"] --> DO
DO --> TY["dnsext-types"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Plan for a Haskell toolchain.
The README contains only a link to the project website.

## What it is not
Not a product documented from the repository.
No licence declared in the catalog.

## Alternatives
None named in the README.

## For you
Skip, because DNS infrastructure in Haskell is far from your line of work.
