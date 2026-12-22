---
schema: 1
depot: SteamRE/DepotDownloader
source_readme_sha: 9c021c48a05e995b
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# SteamRE/DepotDownloader

> Téléchargeur en ligne de commande de dépôts de contenu Steam, basé sur SteamKit2.

## Le problème
Le client Steam ne propose pas simplement de récupérer un manifeste précis ou d'automatiser un téléchargement.

## Ce que ça fait vraiment
Télécharge les dépôts d'une application, une version de manifeste, une branche ou un objet du Workshop.
Utilise un compte anonyme par défaut, ou ton compte avec code 2FA ou QR code.
Filtre par système, architecture, langue ou liste de fichiers, et peut vérifier les sommes de contrôle.

## Comment c'est branché
```mermaid
flowchart TD
  PG["Program.cs"] --> CFG["DownloadConfig.cs"]
  CFG --> CD["ContentDownloader.cs"]
  CD --> S3["Steam3Session.cs"]
  CD --> CDN["CDNClientPool.cs"]
  CD --> MAN["ProtoManifest.cs"]
```

## Essayer
```bash
winget install --exact --id SteamRE.DepotDownloader
brew tap steamre/tools
brew install depotdownloader
./DepotDownloader -app 730 -depot 731 -manifest 7617088375292372759
```

## Coût et pièges
Gratuit ; .NET 8 et console obligatoire. Le contenu restreint demande un compte autorisé.
Passer le mot de passe en option le laisse dans l'historique du shell : préférer la saisie interactive.

## Ce que ce n'est pas
Pas d'interface graphique, et aucun accès à des contenus que ton compte ne possède pas.
Des éditeurs bloquent le téléchargement d'anciens manifestes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil autour du jeu vidéo, sans usage data ou IA évident.

