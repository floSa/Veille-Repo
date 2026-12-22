---
schema: 1
depot: qjfoidnh/BaiduPCS-Go
source_readme_sha: f460e6c6a34b3601
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# qjfoidnh/BaiduPCS-Go

> **Client en ligne de commande** pour le disque Baidu, avec commandes façon shell Linux.

## Le problème
Le client officiel se prête mal aux scripts et aux serveurs.
On veut transférer des fichiers depuis un terminal.

## Ce que ça fait vraiment
Liste, télécharge en parallèle avec reprise, téléverse jusqu'à 128 Go et transfère des partages.
Gère plusieurs comptes, un shell interactif et le téléchargement hors ligne.
La reprise à l'envoi n'est plus prise en charge.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> S["pcsliner.go"]
  S --> R["runner.go"]
  R --> D["download.go"]
  R --> U["upload.go"]
  D --> API["baidupcs.go"]
  D --> DL["downloader.go"]
  U --> UL["uploader.go"]
```

## Essayer
```bash
BaiduPCS-Go login -cookies=<Cookies>
BaiduPCS-Go ls
BaiduPCS-Go d /我的资源/1.mp4
```

## Coût et pièges
Connexion par cookies ou BDUSS à protéger. Pas d'accélération pour les comptes ordinaires : trop de threads provoque un bridage.

## Ce que ce n'est pas
Pas un contournement des limites de vitesse.
Dépend des interfaces Baidu, dont les changements ont déjà cassé des fonctions.

## Alternatives
iikira/BaiduPCS-Go : projet d'origine, dont ce dépôt est la suite enrichie.

## Pour toi
À ignorer sauf si des données te sont livrées via Baidu ; ne confie alors que les cookies d'un compte secondaire.

