# toptal/granite

> **Business action architecture framework for Ruby on Rails applications.**

## The problem
Business logic gets scattered across Rails models and controllers.

## What it actually does
An action checks policies and preconditions and executes its steps in a transaction.
Projectors expose it through Rails routing.
RSpec matchers help test it.

## How it is wired
```mermaid
flowchart TD
  H["granite/controller.rb"] --> J["dispatcher.rb"]
  J --> A["action.rb"]
  A --> C["policies.rb"]
  A --> B["preconditions.rb"]
  A --> D["steps.rb"]
  D --> E["transaction_manager.rb"]
  A --> F["projector.rb"]
```

## Trying it
```bash
gem install granite
bin/setup
docker-compose up
rspec
```

## Cost and gotchas
Free (MIT). Requires Ruby and Rails; Docker for the repository's tests.
The RuboCop plugin requires RuboCop 1.72+.

## What it is not
Not a replacement for Rails.
The README refers to external documentation for usage.

## Alternatives
None named in the README.

## For you
Skip: Rails architecture, outside your Python and ML stack.
