---
schema: 1
depot: win-acme/win-acme
source_readme_sha: 7ada8893629c7256
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# win-acme/win-acme

> **Client ACMEv2 pour Windows** qui obtient et renouvelle des certificats TLS, pour administrateurs système.

## Le problème
Créer, installer et renouveler à la main des certificats sur IIS, Apache ou Exchange est répétitif, et un oubli coupe le service.

## Ce que ça fait vraiment
Interface simple pour IIS local, interface avancée pour d'autres cas, mode non interactif en ligne de commande. Crée une tâche planifiée de renouvellement. Valide par DNS, HTTP ou TLS, gère les wildcards et stocke en magasin Windows, PEM, PFX ou KeyVault. Extensible par scripts PowerShell et plugins C#.

## Comment c'est branché
```mermaid
flowchart TD
  prog["src/main/Program.cs"] --> wacs["src/main.lib/Wacs.cs"]
  wacs --> exec["src/main.lib/RenewalExecutor.cs"]
  exec --> order["src/main.lib/OrderProcessor.cs"]
  order --> acme["Clients/Acme/AcmeClient.cs"]
  exec --> valid["Plugins/ValidationPlugins/Dns"]
  exec --> inst["Plugins/InstallationPlugins/IIS"]
  wacs --> task["Services/TaskSchedulerService.cs"]
```

## Essayer
```bash
dotnet tool install win-acme --global
wacs.exe
```

## Coût et pièges
Gratuit ; les autorités comme ZeroSSL proposent aussi des certificats payants. La voie `dotnet tool` suppose .NET Core installé ; sinon télécharger le zip.

## Ce que ce n'est pas
Pas un outil Linux : il vise Windows. Il n'émet pas de certificats lui-même, il dialogue avec un service ACME tiers. Le dépôt est maintenu officiellement par ZeroSSL.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour de la data ou de l'IA : utile seulement si tu héberges toi-même un service sur un serveur Windows.

