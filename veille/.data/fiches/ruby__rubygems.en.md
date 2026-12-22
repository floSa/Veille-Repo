# ruby/rubygems

> Ruby's package manager, with Bundler, for developers who write Ruby.

## The problem
Without dependency management, each machine installs different versions. A Ruby application then stops behaving the same way everywhere.

## What it actually does
The `gem` command builds, publishes, installs and loads packages from RubyGems.org. Bundler, developed in the same repository, resolves a project's versions, installs them and locks them. Both share their version number and are released together. RubyGems already ships with Ruby.

## How it is wired
```mermaid
flowchart TD
  CLI["gem_runner.rb"] --> CM["command_manager.rb"]
  CM --> IC["install_command.rb"]
  IC --> RES["resolver.rb"]
  IC --> INS["installer.rb"]
  IC --> RF["remote_fetcher.rb"]
  BC["bundler/cli.rb"] --> DEF["definition.rb"]
  DEF --> RF2["bundler/fetcher.rb"]
```

## Trying it
```bash
gem install faraday
bundle init
bundle add rspec
bundle install
bundle exec rspec
```

## Cost and gotchas
Free, Ruby 3.0 or newer. The version supplied by the operating system is discouraged and is updated through its own manager.

## What it is not
It is not the RubyGems.org registry, of which it is the client. Nor is it a Ruby version manager.

## Alternatives
None named in the README for package management.

## For you
Skip it unless one of your building blocks is in Ruby: a data and MLOps profile lives mostly in other ecosystems.
