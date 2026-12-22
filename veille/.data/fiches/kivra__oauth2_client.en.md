# kivra/oauth2_client

> **OAuth2 client in Erlang** for consuming protected REST APIs.

## The problem
Obtaining a token and re-authenticating when it expires is repetitive and error-prone.

## What it actually does
Implements the Client Credentials and password flows, with an Azure AD variant. It wraps restclient, replays requests after the token is renewed and keeps a token cache supervised by OTP.

## How it is wired
```mermaid
flowchart TD
  APP["oauth2c_app.erl"] --> SUP["oauth2c_sup.erl"]
  SUP --> CACHE["oauth2c_token_cache.erl"]
  CORE["oauth2c.erl"] --> CACHE
  HRL["include/oauth2c.hrl"] --> CORE
  TEST["oauth2c_SUITE.erl"] --> CORE
```

## Trying it
No documented shell command; called from the Erlang shell:
```erlang
oauth2c:retrieve_access_token(<<"client_credentials">>, <<"Url">>, <<"Client">>, <<"Secret">>).
```

## Cost and gotchas
Free; you need an Erlang project (rebar build) and an OAuth2 server to connect to.

## What it is not
It is not an authorisation server, and flows with user redirection (authorisation code) are not mentioned.

## Alternatives
No alternative named in the README.

## For you
Skip it outside the Erlang ecosystem: in Python, the usual OAuth2 clients cover this need.
