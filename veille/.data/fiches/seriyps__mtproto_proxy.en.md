# seriyps/mtproto_proxy

> **MTProto proxy in Erlang for accessing Telegram where it is filtered.**

## The problem
Some networks block Telegram and detect proxies through packet inspection.

## What it actually does
Relays Telegram clients to the data centres, with multiplexing.
Offers random-size and fake TLS protocols, with redirection to a real HTTPS site.
Applies connection limits, whitelists and blacklists, per-domain secrets.

## How it is wired
```mermaid
flowchart TD
  APP["mtproto_proxy_app.erl"] --> H["mtp_handler.erl"]
  H --> FT["mtp_fake_tls.erl"]
  H --> OBF["mtp_obfuscated.erl"]
  H --> POL["mtp_policy.erl"]
  H --> DCP["mtp_dc_pool.erl"]
  DCP --> DC["mtp_down_conn.erl"]
```

## Trying it
```bash
docker run -d --network=host seriyps/mtproto-proxy
```

## Cost and gotchas
Free, but you need a server. Change the default secret. In `sni` mode, redirection can relay any HTTPS traffic or loop back on itself.

## What it is not
It is not a general-purpose VPN nor a guarantee of confidentiality: the README advises against Telegram for sensitive matters.

## Alternatives
No alternative repository named in the README.

## For you
Skip, since it is a networking tool for messaging, with no contribution to data or AI.
