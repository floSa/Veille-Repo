# filamentphp/filament

> **UI components** for building applications and admin panels with Laravel.

## The problem
Writing admin tables, forms and dashboards by hand takes a lot of time.

## What it actually does
Provides filterable tables with bulk actions, reactive forms and read-only views.
Adds notifications, dashboard widgets and action modals.
It all rests on Laravel and Livewire, as separate packages in a single repository.

## How it is wired
```mermaid
flowchart TD
  L["Composants Livewire"] --> P["Panel Builder"]
  P --> F["Forms"]
  P --> T["Tables"]
  P --> A["Actions"]
  P --> W["Widgets"]
  S["Support"] --> P
```

## Trying it
No command documented in the README: it points to the getting started guide and a demo.

## Cost and gotchas
Free, MIT licence. Requires PHP and Laravel (outside the list of prerequisites).

## What it is not
Not a standalone tool: without a Laravel application, it has no use.
Not a generic front-end kit for other frameworks.

## Alternatives
None named in the README.

## For you
In Python, this choice would impose a whole PHP stack: ignore it unless your back office is already on Laravel.
