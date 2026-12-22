# dotnet/maui

> **C# and XAML framework** to build mobile and desktop applications from a single codebase.

## The problem
Maintaining a separate application for Android, iOS, macOS and Windows multiplies the work.

## What it actually does
You define shared windows and controls, which platform-specific handlers translate into native UI.
It includes graphics, device services and Blazor hosting in a WebView.
It is the successor of Xamarin.Forms, extended to the desktop.

## How it is wired
```mermaid
flowchart TD
  D["développeur"] --> W["Window.cs"]
  W --> V["View.cs"]
  V --> B["BindableObject.cs"]
  V --> I["IView.cs"]
  V --> H["Handlers de plateforme"]
  H --> N["interface native"]
  D --> Bl["BlazorWebView.cs"]
```

## Trying it
```bash
dotnet workload install maui
dotnet new maui -n NewApp
```

## Cost and gotchas
Free under MIT. .NET SDK and MAUI workload required, plus each platform's tools.
More than 1,400 open tickets.

## What it is not
No Linux or native web target according to the README.
Not a Python library nor a data analysis tool.

## Alternatives
not documented

## For you
Skip it: C# application development, unrelated to data or MLOps.
