---
schema: 1
depot: crmeb/CRMEB
source_readme_sha: be8bbcc34de805d9
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# crmeb/CRMEB

> **Système de commerce en ligne** en PHP, pour boutiques WeChat, web et mobile.

## Le problème
Monter une boutique multi-canal avec paiement et promotions depuis zéro est long.

## Ce que ça fait vraiment
Catalogue, panier, commandes, paiements et comptes clients.
Plus de vingt modules marketing, éditeur de pages par glisser-déposer, thèmes.
ThinkPHP 6, ElementUI et UniApp, avec API d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  SH(("Client")) --> API["app/api"]
  ADM(("Marchand")) --> AAPI["app/adminapi"]
  API --> SRV["app/services"]
  AAPI --> SRV
  SRV --> DAO["app/dao"]
  DAO --> DB[("MySQL")]
```

## Essayer
```bash
docker run -d --name crmeb -p 8080:80 ccr.ccs.tencentyun.com/crmebky_php/crmebky:latest
```

## Coût et pièges
Besoin réel : PHP 7.1 à 7.4, MySQL, Redis optionnel. Thèmes en partie payants.
Mots de passe de démonstration à changer ; ne pas ouvrir 3306 et 6379 au monde.

## Ce que ce n'est pas
Pas un service hébergé. La pile repose sur des versions PHP anciennes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : commerce en PHP tourné vers le marché chinois, loin de la data et du MLOps.

