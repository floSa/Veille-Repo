---
schema: 1
depot: hiddify/hiddify-app
source_readme_sha: 124659775e684887
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# hiddify/hiddify-app

> **Client** proxy multiplateforme fondé sur Sing-box, pour importer des abonnements et se connecter.

## Le problème
Gérer des protocoles proxy variés et leurs abonnements sur chaque système demande des outils distincts et techniques.

## Ce que ça fait vraiment
Application Flutter pour Android, iOS, Windows, macOS et Linux.
Elle importe des liens d'abonnement (Sing-box, V2ray, Clash), les met à jour et choisit un nœud selon la latence.
Le moteur Sing-box, appelé par FFI ou canaux natifs, assure le tunnel.
Profils et préférences sont stockés en local, avec affichage du trafic et des jours restants.

## Comment c'est branché
```mermaid
flowchart TD
  W["UI Widgets"] --> N["State Notifiers"]
  N --> R["Repositories"]
  R --> D["Data Providers"]
  R --> S["singbox_service.dart"]
  S --> E["Moteur Sing-box"]
  X["Serveurs d'abonnement"] --> D
```

## Essayer
Aucune commande documentée : le README propose les boutiques d'applications et le téléchargement direct, puis renvoie au wiki.

## Coût et pièges
L'application est gratuite, mais il faut un serveur ou un abonnement proxy fourni par ailleurs, à ta charge.
Licence non reconnue par GitHub : la lire avant toute réutilisation.

## Ce que ce n'est pas
Pas un fournisseur de VPN : aucun serveur n'est fourni.
Pas une bibliothèque réutilisable. La confiance repose sur le serveur que tu configures.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Outil réseau personnel sans lien avec un pipeline data ou IA : à ne retenir que pour un besoin de connexion en pays filtré.

