# engineyard/rails_metrics

> Rails engine that records ActiveSupport notifications and displays slow queries and views, for Rails developers.

## The problem
In a Rails application, it is hard to see which queries, actions or template renders are slow without instrumenting by hand.

## What it actually does
The engine listens to ActiveSupport::Notifications, puts them in an in-memory queue, then threads write them to the database. A "/rails_metrics" page shows per-request charts. Only ActiveRecord is supported; MySQL and PostgreSQL work, SQLite does not because of the threads. Notifications can be ignored by pattern or by block.

## How it is wired
```mermaid
flowchart TD
  EN["engine.rb"] --> MW["middleware.rb"]
  MW --> PP["payload_parser.rb"]
  PP --> AC["async_consumer.rb"]
  AC --> STO["store.rb"]
  STO --> AR["orm/active_record.rb"]
  CT["rails_metrics_controller.rb"] --> AR
  CT --> VW["index.html.erb"]
```

## Trying it
```bash
gem install rails_metrics
rails g rails_metrics Metric
```
Then add `gem "rails_metrics"` to the development group of the Gemfile, run the migration, restart and open "/rails_metrics".

## Cost and gotchas
Free (MIT). Requires Ruby and a Rails application, plus MySQL or PostgreSQL. The last push dates from 2011: compatibility with current Rails is not documented.

## What it is not
It is not a production monitoring tool: the README recommends it for development only. It is not independent of Rails or of the ActiveRecord ORM.

## Alternatives
No alternative named in the README.

## For you
Ignore: a Ruby/Rails stack unrelated to a data / AI / MLOps profile, and a project with no activity since 2011.
