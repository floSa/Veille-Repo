# drakmor/nanoDNS

> **Minimal DNS proxy** running on a PS4 or PS5 console to block domains.

## The problem
A console contacts the manufacturer's servers, and filtering those domains otherwise requires external network hardware.

## What it actually does
A C program that listens on port 53, answers itself for domains matching local masks (except exceptions) and forwards the rest to upstream resolvers. It logs queries and responses in `/data/nanodns`.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> M["main.c"]
  CONF["nanodns.ini"] --> M
  M --> OV["section overrides"]
  M --> EXC["section exceptions"]
  M --> UP["résolveurs amont"]
  M --> LOG["nanodns.log"]
```

## Trying it
```bash
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
make
make test PS5_HOST=<ps5-ip-or-hostname>
```

## Cost and gotchas
Free, but you need the payload SDK and a console able to run payloads, which implies a modified console. The log is overwritten at each start.

## What it is not
It is not a general-purpose DNS server: overrides are IPv4 only. The default configuration blocks PlayStation domains.

## Alternatives
None cited in the README.

## For you
Skip it: a modified-console tool, with no use in data or MLOps.
