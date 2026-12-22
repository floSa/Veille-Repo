# RotherOSS/otobo

> **Web ticketing system** for IT support and customer service, a fork of OTRS.

## The problem
A support desk without a tool loses requests and their history.

## What it actually does
Manages tickets, queues, a customer portal and an FAQ knowledge base.
Automates processes and extends with an ITSM and CMDB component.
Offers REST and SOAP web services, plus a package manager.

## How it is wired
```mermaid
flowchart TD
  CL["Customer Login"] --> AJ["AJAX Layer (Core.AJAX.js)"]
  AL["Agent Login"] --> AJ
  AJ --> TB["Ticketing Backend"]
  TB --> ST[("Ticket Store")]
  AD["Agent Dashboard"] --> TS["Ticket Search"]
  TS --> TA["Ticket Actions"]
  TA --> TB
```

## Trying it
No command documented in the README; see https://doc.otobo.org/.

## Cost and gotchas
Installing and running a full service, see the prerequisites in the documentation.
Paid services and managed hosting from Rother OSS; about 247 open tickets.

## What it is not
Not a free SaaS nor official OTRS.
The server side was not analysed in the diagram.

## Alternatives
- OTRS Community Edition: the original project that OTOBO is a fork of.

## For you
Watch: a possible source of support data to classify automatically, but heavy to run for a single use.
