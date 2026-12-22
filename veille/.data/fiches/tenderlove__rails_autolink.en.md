# tenderlove/rails_autolink

> **Ruby gem** that gives Rails back the `auto_link` method, for migrated applications.

## The problem
Rails 3.1 removed `auto_link`, which turned URLs and email addresses into links.

## What it actually does
Converts URLs and emails into HTML links, either one, the other or both.
Sanitizes the output by default.
Accepts HTML attributes and a block to shorten link text.

## How it is wired
```mermaid
flowchart TD
  M["rails_autolink.rb"] --> H["helpers.rb"]
  G["gemspec"] --> M
  G --> V["version.rb"]
  R["Rakefile"] --> T["test_rails_autolink.rb"]
  T --> H
```

## Trying it
```ruby
gem 'rails_autolink'
```
```bash
bundle install
```

## Cost and gotchas
Actual requirement: Ruby and Rails above 3.1. `:sanitize => false` opens the door to script injection. Last push in 2023.

## What it is not
Not a Markdown parser nor a general sanitizing tool. No use outside Rails.

## Alternatives
None named in the README.

## For you
Skip it: a Rails utility, outside your Python and data domain.
