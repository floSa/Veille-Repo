# kgrzybek/modular-monolith-with-ddd

> **Sample .NET application** showing a modular monolith designed with DDD.

## The problem
Architecture examples are often too simple to show real decisions.

## What it actually does
Manages Meetup-style meeting groups: isolated modules, CQRS, events between modules with outboxes and inboxes, event sourcing for payments.
SQL Server with one schema per module.
Decisions documented in C4.

## How it is wired
```mermaid
flowchart TD
  API["API Startup.cs"] --> ME["MeetingsModule"]
  API --> PAY["PaymentsModule"]
  ME --> AGG["Meeting.cs"]
  AGG --> SQL[("SQL Server")]
  AGG --> OUT["ProcessOutboxJob"]
  OUT --> BUS["InMemoryEventBus"]
  PAY --> ES[("SQL Stream Store")]
```

## Trying it
No command reproduced here: the truncated README provides none; the architecture mentions `docker-compose.yml`.

## Cost and gotchas
.NET 8, SQL Server and IdentityServer4. The README sets a political condition of use regarding the war in Ukraine.

## What it is not
Not a product to deploy: infrastructure and deployment are out of scope.
Not the only good architecture, by its own admission.

## Alternatives
None named in the README.

## For you
Watch it: useful reading for the outbox and inbox patterns in a pipeline, even though the code is in C#.
