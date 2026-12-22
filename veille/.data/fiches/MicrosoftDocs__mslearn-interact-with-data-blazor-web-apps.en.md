# MicrosoftDocs/mslearn-interact-with-data-blazor-web-apps

> **Code from a Microsoft Learn module**: pizza ordering with Blazor Server.

## The problem
Learning to handle data in a Blazor interface requires a guided example.

## What it actually does
`Program.cs` starts the host, `App.razor` loads the layout and the Index page, which handles classes such as `Pizza` and `Order`.

## How it is wired
```mermaid
flowchart TD
  PROG["Program.cs"] --> HOST["Pages/_Host.cshtml"]
  HOST --> APP["App.razor"]
  APP --> LAY["MainLayout.razor"]
  LAY --> IDX["Pages/Index.razor"]
  IDX --> PIZ["Model/Pizza.cs"]
  IDX --> ORD["Model/Order.cs"]
```

## Trying it
No documented commands: the README contains only legal notices.

## Cost and gotchas
Free. Content under CC-BY-4.0, code under MIT according to the README; .NET SDK required.

## What it is not
It is not a production application nor a project template.

## Alternatives
No alternative named in the README.

## For you
Skip unless you are learning Blazor: no data or AI value.
