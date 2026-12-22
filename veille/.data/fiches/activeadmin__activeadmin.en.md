# activeadmin/activeadmin

> **Ruby on Rails framework** to generate administration interfaces with a DSL.

## The problem
Every Rails application needs a back office.
Writing it page by page is repetitive.

## What it actually does
You declare resources in a DSL; it produces controllers, views, filters and batch actions.
Relies on Devise, Ransack, Kaminari, Formtastic, Arbre and Tailwind.
Generators integrate it into an existing Rails project.

## How it is wired
```mermaid
flowchart TD
  DSL["lib/active_admin.rb"] --> C["app/controllers/active_admin"]
  G["lib/generators/active_admin"] --> C
  C --> V["app/views/active_admin"]
  V --> JS["app/javascript/active_admin"]
  DSL --> H["lib/active_admin/helpers"]
  DSL --> A["authorization_adapter.rb"]
```

## Trying it
No command documented in the README: it points to the documentation.

## Cost and gotchas
Real need: Ruby and a Rails application.
Enterprise offering through the Tidelift subscription.

## What it is not
Not a standalone administration tool nor an analytics dashboard tool.

## Alternatives
None named in the README.

## For you
Skip it: useful only in a Rails project, far from a Python data stack.
