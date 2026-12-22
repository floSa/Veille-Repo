# vaadin/flow

> Server-side **Java web framework**, for building interfaces without writing client JavaScript.

## The problem
A Java team that wants a web interface otherwise has to maintain a second language, a separate front end and an API between the two.

## What it actually does
`flow-server` holds the server-side component model and `flow-client` the browser engine. Modules integrate Spring, Quarkus and CDI, others handle the frontend build and the development server.

## How it is wired
```mermaid
flowchart TD
  HTML["flow-html-components"] --> SRV["flow-server"]
  DATA["flow-data"] --> SRV
  SRV <--> CLI["flow-client"]
  SPR["vaadin-spring"] --> SRV
  QRK["vaadin-quarkus"] --> SRV
  PLG["flow-plugins"] --> BT["flow-build-tools"]
  BT --> SRV
```

## Trying it
No command documented in the README; it points to the official documentation.

## Cost and gotchas
Apache-2.0, but the old LTS branches are under commercial support. Java 21 and Spring Boot 4 for the 25 series. About 1,400 open issues.

## What it is not
It is neither a ready-to-use data dashboard tool nor Hilla, whose tickets are tracked in another repository.

## Alternatives
- vaadin/hilla: another approach in the Vaadin ecosystem, with its own repository.

## For you
Skip for a data or ML profile: this is Java web development; Python tools are better suited to a model demo.
