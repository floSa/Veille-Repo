# tdlib/telegram-bot-api

> **Self-hosted server for the Telegram Bot API**, for bot developers.

## The problem
The hosted API limits file sizes and webhook options.

## What it actually does
Built on TDLib: each HTTP request becomes a request handed to a per-bot client.
In `--local` mode: unlimited downloads, uploads up to 2,000 MB, webhooks over HTTP on any port.

## How it is wired
```mermaid
flowchart TD
  MAIN["telegram-bot-api.cpp"] --> HS["HttpServer.h"]
  HS --> HC["HttpConnection.cpp"]
  HC --> Q["Query.cpp"]
  Q --> CM["ClientManager.cpp"]
  CM --> CL["Client.cpp"]
  CL --> WH["WebhookActor.cpp"]
```

## Trying it
```sh
git clone --recursive https://github.com/tdlib/telegram-bot-api.git
cd telegram-bot-api
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --target install
```

## Cost and gotchas
You need to obtain your `api_id` and `api_hash`, and compile with OpenSSL, zlib and gperf.
HTTP only: plan for a TLS proxy. Call `logOut` before migrating a bot.

## What it is not
Not a bot framework, nor a standalone Telegram.

## Alternatives
None named in the README.

## For you
Useful if an alerting or AI assistant bot needs to handle large files; otherwise the hosted API is enough.
