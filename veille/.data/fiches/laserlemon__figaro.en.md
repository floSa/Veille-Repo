# laserlemon/figaro

> **Rails application configuration** through environment variables, from an unversioned YAML file.

## The problem
Secrets written in code or committed to version control leak, and local development mixes up settings.

## What it actually does
Loads `config/application.yml`, ignored by Git, into `ENV`, with values per environment.
Can require keys at startup.
The `figaro` command pushes these values to Heroku.

## How it is wired
```mermaid
flowchart TD
  RT["railtie.rb"] --> APP["rails/application.rb"]
  APP --> YML["config/application.yml"]
  APP --> ENV["env.rb"]
  BIN["bin/figaro"] --> CLI["cli.rb"]
  CLI --> INS["install.rb"]
  CLI --> HK["heroku_set.rb"]
```

## Trying it
```bash
bundle exec figaro install
figaro heroku:set -e production
```

## Cost and gotchas
Ruby and Rails required. Version 2 is announced as discontinued by the author; values are converted to strings, with no nested structure.

## What it is not
Not a secrets vault: the YAML stays in plain text on disk.

## Alternatives
- dotenv: per-environment files and use outside Rails.

## For you
Skip it: a Ruby tool, and in Python environment variables with an unversioned file already do this job.
