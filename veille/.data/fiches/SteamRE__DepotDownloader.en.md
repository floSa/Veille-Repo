# SteamRE/DepotDownloader

> Command-line downloader for Steam content depots, built on SteamKit2.

## The problem
The Steam client offers no simple way to fetch a specific manifest or to automate a download.

## What it actually does
Downloads an application's depots, a manifest version, a branch or a Workshop item.
Uses an anonymous account by default, or your account with a 2FA code or QR code.
Filters by system, architecture, language or file list, and can verify checksums.

## How it is wired
```mermaid
flowchart TD
  PG["Program.cs"] --> CFG["DownloadConfig.cs"]
  CFG --> CD["ContentDownloader.cs"]
  CD --> S3["Steam3Session.cs"]
  CD --> CDN["CDNClientPool.cs"]
  CD --> MAN["ProtoManifest.cs"]
```

## Trying it
```bash
winget install --exact --id SteamRE.DepotDownloader
brew tap steamre/tools
brew install depotdownloader
./DepotDownloader -app 730 -depot 731 -manifest 7617088375292372759
```

## Cost and gotchas
Free; .NET 8 and a console are required. Restricted content needs an authorized account.
Passing the password as an option leaves it in the shell history: prefer interactive entry.

## What it is not
No graphical interface, and no access to content your account does not own.
Some publishers block downloading old manifests.

## Alternatives
No alternative named in the README.

## For you
Skip it: a tool around video games, with no obvious data or AI use.
