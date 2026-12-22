---
schema: 1
depot: dotnet/blazor-samples
source_readme_sha: 45f70e2d0904cb4d
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dotnet/blazor-samples

> Applications d'exemple qui accompagnent la documentation Microsoft de Blazor, pour développeurs .NET.

## Le problème
Des extraits isolés dans une documentation ne montrent pas comment assembler une application complète avec authentification ou appel d'API.

## Ce que ça fait vraiment
Le dépôt range des applications par version de .NET puis par scénario : Web App, WebAssembly, MAUI hybride, SignalR, appel d'API, OIDC et Entra ID. Chaque article de la documentation renvoie vers un dossier. On peut ne récupérer qu'un seul exemple.

## Comment c'est branché
```mermaid
flowchart TD
  README["README.md"] --> V10["10.0"]
  V10 --> WEB["BlazorSample_BlazorWebApp"]
  V10 --> WASM["BlazorSample_BlazorWebAssembly"]
  V10 --> MAUI["MauiBlazorWebIdentity"]
  V10 --> API["BlazorWebAppCallWebApi"]
  V10 --> OIDC["BlazorWebAppOidcBffAutoYarpAspire"]
```

## Essayer
```bash
git clone --depth 1 --filter=blob:none https://github.com/dotnet/blazor-samples.git --sparse
cd blazor-samples
git sparse-checkout init --cone
git sparse-checkout set 10.0/BlazorSample_BlazorWebApp
```

## Coût et pièges
Gratuit, licence CC-BY-4.0. Le SDK .NET est nécessaire pour exécuter les exemples ; certains demandent un tenant Entra ID ou un fournisseur OIDC.

## Ce que ce n'est pas
Ce n'est pas un gabarit prêt pour la production : le README demande de suivre les consignes de sécurité des articles. Les anciens exemples de fragments ne sont pas tous exécutables.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors projet .NET : rien ici ne touche la donnée ou le ML, c'est un support de documentation web.

