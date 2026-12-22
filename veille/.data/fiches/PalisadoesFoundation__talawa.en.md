# PalisadoesFoundation/talawa

> Flutter **mobile application** for managing members, groups and events for associations and companies.

## The problem
An organisation has to manage members, groups, registrations and bookings without multiplying tools.

## What it actually does
Mobile client of the Talawa platform: memberships, groups, event registrations, recurring meetings, room booking.
It depends on talawa-api; administration is done with talawa-admin.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> views["lib/views"]
  views --> vm["lib/view_model"]
  vm --> serv["lib/services"]
  serv --> mod["lib/models"]
  loc["lib/locator.dart"] --> vm
  test["test/"] --> vm
```

## Trying it
No command in the README; the steps are in INSTALLATION.md.

## Cost and gotchas
Free, but you must deploy the talawa-api server. An educational project fed by student internships.

## What it is not
Not standalone: without the API, the application is useless.
Not a consumer social network.

## Alternatives
- None cited in the README.

## For you
Skip: mobile association management, with no data or AI component.
