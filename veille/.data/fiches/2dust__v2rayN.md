---
schema: 1
depot: 2dust/v2rayN
source_readme_sha: 2376917589f395da
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# 2dust/v2rayN

> **Client graphique de proxy** pour Windows, Linux et macOS, pilotant des cœurs comme Xray et sing-box.

## Le problème
Gérer des configurations de proxy et plusieurs cœurs à la main est pénible.

## Ce que ça fait vraiment
Application .NET avec interface XAML et une bibliothèque de services `ServiceLib`.
Elle gère les serveurs, génère la configuration des cœurs externes, mesure les débits et règle le proxy système.
Ces détails viennent du code ; le README ne donne que téléchargement, wiki et vérification GPG.

## Comment c'est branché
```mermaid
flowchart TD
  user["User"] --> views["Views"]
  views --> vm["ViewModels"]
  vm --> service["ServiceLib"]
  service --> models["Models"]
  service --> cores["Xray, sing-box"]
```

## Essayer
Aucune commande documentée : télécharger depuis la page Releases.

## Coût et pièges
Gratuit, mais il faut disposer de ses propres serveurs proxy. Vérifier la signature GPG du fichier téléchargé.

## Ce que ce n'est pas
Pas un VPN ni un fournisseur de serveurs. La version mobile est un projet séparé.

## Alternatives
- 2dust/v2rayNG : la version pour téléphone.

## Pour toi
Aucun lien avec la data, l'IA ou le MLOps : c'est un outil réseau personnel, à ne pas suivre en veille.

