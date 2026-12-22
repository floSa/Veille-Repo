# rack/rack

> **Minimal interface** between web servers and Ruby applications, the foundation of Ruby web frameworks.

## The problem
Without a common convention, every Ruby web framework would have to adapt to every server.

## What it actually does
Reduces an HTTP request to a single call with a status, headers and body response.
Ships middleware: logging, compression, static files, ETag, conformance checking.
Provides `Rack::Request`, `Rack::Response` and limits on parameters and uploaded files.

## How it is wired
```mermaid
flowchart TD
  RACK["lib/rack.rb"] --> B["builder.rb"]
  B --> STAT["static.rb"]
  B --> DEF["deflater.rb"]
  B --> REQ["request.rb"]
  REQ --> QP["query_parser.rb"]
  SPEC["SPEC.rdoc"] --> LINT["lint.rb"]
```

## Trying it
```bash
gem install rack
gem install rackup
rackup
curl http://localhost:9292
```

## Cost and gotchas
Ruby is required. Create a `config.ru` first. Versions 3.0 and earlier are no longer or barely maintained, and `base64` must be added as a dependency from Ruby 3.4.

## What it is not
It is not a complete web framework or a server. Sessions and `rackup` are separate gems.

## Alternatives
No alternative named in the README, only complementary gems.

## For you
Skip for a data or AI profile working in Python; the equivalent idea exists there without going through Ruby.
