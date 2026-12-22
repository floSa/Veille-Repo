# octokit/octokit.rb

> Ruby client for the GitHub API, to automate repositories, users and applications.

## The problem
Calling the REST API by hand forces you to handle authentication, pagination and errors. That code repeats in every script.

## What it actually does
`Octokit::Client` exposes endpoints as Ruby methods and returns objects with fields. It handles OAuth tokens, GitHub App, netrc, automatic pagination and typed exceptions. It covers GitHub Enterprise, admin API included. HTTP behaviour is extended through Faraday middlewares.

## How it is wired
```mermaid
flowchart TD
  E["lib/octokit.rb"] --> C["lib/octokit/client.rb"]
  C --> A["lib/octokit/authentication.rb"]
  C --> G["lib/octokit/arguments.rb"]
  S["spec/octokit"] --> C
  K["spec/cassettes"] --> S
```

## Trying it
```bash
gem install octokit
script/bootstrap
script/test
```

## Cost and gotchas
Requires a GitHub token and is subject to rate limits. No network timeout by default: you have to configure it.

## What it is not
It is not a command-line tool or a Python client. Automatic pagination suits very long lists poorly.

## Alternatives
None named in the README.

## For you
Skip unless you automate in Ruby: your GitHub tooling will come more naturally in your own language.
