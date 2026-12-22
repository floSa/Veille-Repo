---
schema: 1
depot: 1wc10086/Han1mePlus
source_readme_sha: d7a6c7c32726a4fb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# 1wc10086/Han1mePlus

> **Client Flutter non officiel** pour le site de vidéos pour adultes Hanime1.

## Le problème
Le site se consulte dans un navigateur, sans application native avec téléchargements ni synchronisation.

## Ce que ça fait vraiment
Application Material 3 pour Android, iOS, Windows, macOS et Linux. Les pages appellent un dépôt de données qui interroge le site via une session Cloudflare et un client HTTP natif, avec téléchargements locaux et synchronisation WebDAV.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> RT["app_router.dart"]
  RT --> VP["video_page.dart"]
  VP --> REPO["han1me_repository.dart"]
  REPO --> API["han1me_api.dart"]
  API --> CF["cloudflare_session.dart"]
  REPO --> DL["download_repository.dart"]
  DL --> WD["webdav_sync_service.dart"]
```

## Essayer
Aucune commande documentée : télécharger la dernière version dans les releases.

## Coût et pièges
Gratuit. Réservé aux majeurs ; le respect des conditions du site et de la loi est à la charge de l'utilisateur. Aucune garantie de continuité. La nécessité d'un compte n'est pas détaillée dans le README.

## Ce que ce n'est pas
Ce n'est pas une application officielle. Tout changement du site peut la rendre inutilisable, et un seul auteur la maintient.

## Alternatives
Aucune comparée ; le README cite Han1meViewer comme source d'inspiration.

## Pour toi
À ignorer : client d'un service pour adultes, sans intérêt professionnel en data ou IA.

