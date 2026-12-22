# rails-api/active_model_serializers

> **JSON serialization** for Ruby on Rails applications, now in reduced maintenance.

## The problem
Building a Rails API's JSON by hand scatters the format all over the code.

## What it actually does
Defines serializers for the models of a Rails application.
The 0.10.x branch is maintained without active development; the master branch is unreleased.
A next, more explicit version is described as in progress.

## How it is wired
Simplified diagram based on the card, with no serializer code on this branch.
```mermaid
flowchart TD
  readme["README.md"] --> branche["0-10-stable"]
  gem["active_model_serializers.gemspec"] --> rake["Rakefile"]
  rake --> ci["travis et appveyor"]
  readme --> log["CHANGELOG-0-10.md"]
  contrib["CONTRIBUTING.md"] --> rfc["docs/rfcs/template.md"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, MIT. Requires a Ruby on Rails project; the master documentation matches no released version.

## What it is not
It is no longer an evolving project: most of the former maintainers have left.
It is not usable outside the Ruby ecosystem.

## Alternatives
jsonapi-rb: for a modular JSON:API implementation.
blueprinter: declarative serialization with composable views.
Alba: serialization independent of any specification.

## For you
Skip: Ruby ecosystem and a project running out of steam, of no interest for a Python stack.
