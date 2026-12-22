# chrisk/fakeweb

> Ruby library that fakes HTTP responses in tests, without touching the code.

## The problem
Tests that call real services are slow, unstable and dependent on the network.

## What it actually does
It intercepts Net::HTTP globally: you register a URI and its response, fixed, replayed or rotating. It can block any real call, with an allow list, and keeps the last request for assertions.

## How it is wired
```mermaid
flowchart TD
  A["lib/fakeweb.rb"] --> B["lib/fake_web.rb"]
  B --> REG["registry.rb"]
  B --> NET["ext/net_http.rb"]
  NET --> REG
  REG --> RESP["responder.rb"]
  NET --> SOCK["stub_socket.rb"]
```

## Trying it
```bash
gem install fakeweb
```

## Cost and gotchas
Free, MIT. Ruby required. POST and PUT request bodies are ignored. Last push in 2019.

## What it is not
It is not a fake server: only Net::HTTP and its wrappers are intercepted. Clients based on another stack go straight through.

## Alternatives
None named in the README.

## For you
Skip: Ruby, old, and a better maintained testing library is the obvious choice for a new project.
