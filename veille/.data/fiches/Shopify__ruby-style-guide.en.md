# Shopify/ruby-style-guide

> Shopify's Ruby **style guide**, with a shared RuboCop configuration to enforce it.

## The problem
Without a common convention, Ruby code reviews get bogged down in debates about form.

## What it actually does
States rules on layout, syntax, naming, exceptions, collections and tests, with good and bad examples.
The `rubocop-shopify` gem loads the `rubocop.yml` configuration and two tested in-house cops.
The guide relies heavily on Bozhidar Batsov's.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> LAY["_layouts/default.html"]
  RB["lib/rubocop-shopify.rb"] --> PLG["plugin.rb"]
  PLG --> DEF["config/default.yml"]
  YML["rubocop.yml"] --> DEF
  PLG --> C1["no_return_in_memoization.rb"]
  TC["test/config_test.rb"] --> YML
```

## Trying it
```bash
gem "rubocop-shopify", require: false
```
Put it in the `Gemfile`, then add `inherit_gem: rubocop-shopify: rubocop.yml` to the RuboCop configuration.

## Cost and gotchas
Free. Requires a Ruby project with RuboCop. The `Include` and `Exclude` settings are merged with RuboCop's defaults.

## What it is not
Not a complete Rails guide nor an official Ruby standard. These are Shopify's choices, sometimes against the grain, such as the preference for literal arrays over `%w`.

## Alternatives
- rubocop-hq/ruby-style-guide: the community guide this one is adapted from.

## For you
Skip: only useful if you write Ruby, which is rare in data and AI.
