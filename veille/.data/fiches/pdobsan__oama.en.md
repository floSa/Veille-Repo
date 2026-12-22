# pdobsan/oama

> **OAuth2 token manager** for command-line mail clients on Unix.

## The problem
msmtp, isync or mutt can use an OAuth2 token, but cannot obtain or renew it.

## What it actually does
Authorizes accounts with PKCE or the device code flow, then renews tokens automatically.
Stores credentials encrypted with GnuPG or in a Secret Service compatible keyring.
Google and Microsoft are preconfigured; other services are declared in YAML.

## How it is wired
```mermaid
flowchart TD
  A["app/Main.hs"] --> B["OAMa/CommandLine.hs"]
  B --> C["OAMa/Authorization.hs"]
  C --> D["OAMa/PKCE.hs"]
  C --> E["Crypto/Manager.hs"]
  F["OAMa/Environment.hs"] --> C
  E --> G["msmtp et fdm"]
```

## Trying it
```bash
git clone https://github.com/pdobsan/oama
cd oama
cabal update
just build
just install
oama authorize microsoft --device
```

## Cost and gotchas
You need a `client_id` (sometimes a secret) obtained from the provider.
Compiling requires Haskell, ghc 9.12.1 or later; precompiled binaries exist.

## What it is not
It is not a mail client nor a proxy.
It does not run on Windows according to the listed platforms.

## Alternatives
- mutt_oauth2.py: script tied to mutt.
- email-oauth2-proxy: proxy approach.
- pizauth: another token manager.

## For you
Skip unless you read your mail in a terminal, since the need is very targeted.
