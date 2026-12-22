# rack/rack-attack

> **Rack middleware** that blocks and throttles abusive requests, for Rails and Ruby applications.

## The problem
Bots, password brute-forcing and badly written scrapers degrade the security and availability of a web application.

## What it actually does
Compares each request against rules: safelists, blocklists, rate limits, tracks. Fail2Ban and Allow2Ban ban offending clients. Counters go into a cache (Redis, Memcached or `Rails.cache`). Customizable responses and events.

## How it is wired
```mermaid
flowchart TD
  attack["lib/rack/attack.rb"] --> conf["configuration.rb"]
  conf --> safe["safelist.rb"]
  conf --> block["blocklist.rb"]
  conf --> thr["throttle.rb"]
  thr --> cache["cache.rb"]
  cache --> proxy["store_proxy/"]
```

## Trying it
```bash
bundle
gem install rack-attack
```

## Cost and gotchas
Free; Ruby required. No rules by default. An in-memory cache is nearly ineffective with several processes; prefer a dedicated store.

## What it is not
Not a network firewall: it complements `iptables` and nginx rate limiting. It cannot block all abuse.

## Alternatives
None named as a substitute in the README.

## For you
Skip unless you have a Ruby application: your model APIs are generally in Python, where the principle carries over but not the code.
