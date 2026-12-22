# paper-trail-gem/paper_trail

> **A Ruby gem that keeps a history of ActiveRecord models**, for auditing and rollback.

## The problem
Knowing who modified a record, and restoring it, otherwise requires a hand-written log.

## What it actually does
Creates a row in a `versions` table on every create, update or delete, with the previous state.
Lets you rebuild an old state (`reify`) and find the author (`whodunnit`).
Attributes can be ignored or excluded, and the number of versions limited.

## How it is wired
```mermaid
flowchart TD
  hpt["has_paper_trail.rb"] --> mc["model_config.rb"]
  mc --> rt["record_trail.rb"]
  rt --> ev["events/update.rb"]
  ev --> ver["version_concern.rb"]
  ver --> rei["reifier.rb"]
  ver --> ser["serializers/yaml.rb"]
```

## Trying it
```bash
bundle exec rails generate paper_trail:install
bundle exec rails db:migrate
```

## Cost and gotchas
Free; Ruby 3.2 and ActiveRecord 7.1 to 8.1 for recent versions. The `versions` table grows without limit by default.

## What it is not
It is not a diff store: each version contains the whole object.
It does not handle reuse of identifiers.

## Alternatives
No competing gem named in the excerpt; the libraries cited only compare text.

## For you
Skip outside Rails; the idea of keeping the previous state remains useful for designing a data audit.
