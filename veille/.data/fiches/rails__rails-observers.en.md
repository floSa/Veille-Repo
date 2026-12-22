# rails/rails-observers

> **Restores the Active Record observers removed from the Rails 4.0 core.**

## The problem
Older applications depending on observers and sweepers no longer work without them.
Side callbacks bloat the models.

## What it actually does
Provides Active Record Observers, which react to the model lifecycle.
Provides Action Controller Sweepers, which expire caches when models change.
Registration is done in the configuration.

## How it is wired
```mermaid
flowchart TD
  GEMSPEC["rails-observers.gemspec"] --> ENTRY["lib/rails-observers.rb"]
  ENTRY --> RAILS["lib/rails/"]
  ENTRY --> GEN["lib/generators/"]
  TEST["test/"] --> RAILS
  GF["gemfiles/"] --> TEST
```

## Trying it
```bash
gem install rails-observers
```

## Cost and gotchas
Free; Ruby on Rails only.
Last push in 2023 and old test gemfiles: check compatibility with your version.

## What it is not
Not an architecture recommendation for new code.

## Alternatives
None named in the README.

## For you
Skip: Rails legacy, unrelated to data or AI.
