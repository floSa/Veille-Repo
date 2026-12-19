# decidim/decidim

> Ruby on Rails participatory democracy framework for city councils, associations and organizations.

## The problem
Running online consultations, participatory budgets and assemblies requires a complete, transparent and auditable tool.

## What it actually does
A generator creates a Rails application from modular gems: participation spaces (processes, initiatives, assemblies) and components (proposals, meetings, budgets, accountability, comments). An API and authentication (OmniAuth) and authorization modules can be added.

## How it is wired
```mermaid
flowchart TD
  ADM["Administration engine.rb"] --> CORE["Core Engine"]
  PRO["Processes"] --> CORE
  INI["Initiatives"] --> CORE
  MEE["Meetings"] --> CORE
  PROP["Proposals"] --> CORE
  API["API Engine"] --> CORE
```

## Trying it
```bash
gem install decidim
decidim decidim_application
```

## Cost and gotchas
Free. A Ruby on Rails environment is required (Ruby is not in the prerequisites list). AGPL-3.0 license: any application put into production must be published under the same license.

## What it is not
Not a data tool: it is a civic web platform to host and maintain. The modules' internal APIs may change before version 1.0.

## Alternatives
No alternative named in the README.

## For you
Ignore: a participatory democracy platform in Rails, outside your data / AI / MLOps scope.
