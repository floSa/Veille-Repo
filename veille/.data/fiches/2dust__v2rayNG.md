---
schema: 1
depot: 2dust/v2rayNG
source_readme_sha: 3a81d64b6583be71
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# 2dust/v2rayNG

> **Client proxy Android** pour les cœurs Xray et v2fly, version mobile de v2rayN.

## Le problème
Utiliser un proxy V2Ray sur téléphone demande une interface pour gérer profils et connexion.

## Ce que ça fait vraiment
Application Android qui établit un VPN local et s'appuie sur un cœur compilé en Go.
Elle utilise des fichiers geoip et geosite pour le routage, téléchargeables ou importables à la main.
Versions signées GPG.

## Comment c'est branché
```mermaid
flowchart TD
  ui["ui"] --> vm["ViewModels"]
  vm --> config["handler : AngConfigManager"]
  config --> service["V2RayVpnService"]
  service --> native["AndroidLibXrayLite"]
  config --> assets["geoip et geosite"]
```

## Essayer
Aucune commande documentée pour l'usage : télécharger depuis la page Releases.

## Coût et pièges
Gratuit, mais il faut son propre serveur proxy. Le cœur inclus dans l'aar du dépôt est probablement dépassé si on compile soi-même.

## Ce que ce n'est pas
Pas un fournisseur VPN. La version de bureau est un projet séparé.

## Alternatives
- 2dust/v2rayN : la version pour ordinateur.

## Pour toi
Outil réseau personnel sur mobile, sans rapport avec la data ou le MLOps.

