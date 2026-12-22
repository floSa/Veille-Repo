# xiaoyaocz/flutter_dmzj

> A **third-party Flutter client** for the Dmzj manga site, for mobile and desktop.

## The problem
Reading Dmzj comics and novels outside the official app, on several platforms.

## What it actually does
Modules by feature: comics, novels, news, user.
Requests go through a shared HTTP client and models decode the responses.
Services handle the local database, downloads and the account.
Android and iOS, plus Windows, macOS and Linux in beta.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> routes["app_pages.dart"]
  routes --> comic["modules/comic/"]
  routes --> user["modules/user/"]
  comic --> req["comic_request.dart"]
  req --> http["http_client.dart"]
  comic --> dl["comic_download_service.dart"]
  dl --> db["db_service.dart"]
```

## Trying it
```bash
# Aucune commande documentée : télécharger la version dans Releases
# (ipa à signer soi-même sur iOS).
```

## Cost and gotchas
Free, GPL-3.0, commercial use prohibited by the author's statement.
Depends on a third-party service you do not control; last push in April 2025.

## What it is not
Not the official app.
The rights to the works remain with the authors and Dmzj.

## Alternatives
No alternative named in the README.

## For you
Skip: an ageing manga reader in Chinese, unrelated to your profile.
