# dotnet/blazor-samples

> Sample applications that accompany Microsoft's Blazor documentation, for .NET developers.

## The problem
Isolated snippets in documentation do not show how to assemble a complete application with authentication or API calls.

## What it actually does
The repository sorts applications by .NET version then by scenario: Web App, WebAssembly, MAUI hybrid, SignalR, API calls, OIDC and Entra ID. Each documentation article links to a folder. You can fetch a single sample.

## How it is wired
```mermaid
flowchart TD
  README["README.md"] --> V10["10.0"]
  V10 --> WEB["BlazorSample_BlazorWebApp"]
  V10 --> WASM["BlazorSample_BlazorWebAssembly"]
  V10 --> MAUI["MauiBlazorWebIdentity"]
  V10 --> API["BlazorWebAppCallWebApi"]
  V10 --> OIDC["BlazorWebAppOidcBffAutoYarpAspire"]
```

## Trying it
```bash
git clone --depth 1 --filter=blob:none https://github.com/dotnet/blazor-samples.git --sparse
cd blazor-samples
git sparse-checkout init --cone
git sparse-checkout set 10.0/BlazorSample_BlazorWebApp
```

## Cost and gotchas
Free, CC-BY-4.0 license. The .NET SDK is needed to run the samples; some require an Entra ID tenant or an OIDC provider.

## What it is not
It is not a production-ready template: the README asks you to follow the security guidance in the articles. The old snippet samples are not all runnable.

## Alternatives
None named in the README.

## For you
Skip it outside a .NET project: nothing here touches data or ML, it is web documentation material.
