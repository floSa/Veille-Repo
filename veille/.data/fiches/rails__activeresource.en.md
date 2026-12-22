# rails/activeresource

> **Ruby library** that maps REST services onto objects, in the manner of Active Record.

## The problem
Consuming a REST API means writing requests, serialization and error handling by hand.

## What it actually does
A class inheriting from `ActiveResource::Base` with a `site` exposes find, create, update and destroy over HTTP.
It handles JSON or XML, validations, associations, Basic, Bearer or header authentication.
Connection settings are per thread.

## How it is wired
```mermaid
flowchart TD
  entry["active_resource.rb"] --> base["base.rb"]
  base --> conn["connection.rb"]
  conn --> json["json_format.rb"]
  conn --> xml["xml_format.rb"]
  base --> val["validations.rb"]
  base --> coll["collection.rb"]
  mock["http_mock.rb"] --> conn
```

## Trying it
```bash
gem install activeresource
```

## Cost and gotchas
Free; needs Ruby. The server must follow Rails REST conventions.
`lazy_collections` is a transitional setting due to disappear.

## What it is not
It is not a database ORM.
It is not a generic HTTP client.

## Alternatives
No alternative named in the README.

## For you
Skip unless you maintain a Ruby application; in Python the need is handled with other tools.
