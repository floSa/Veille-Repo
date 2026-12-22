---
schema: 1
depot: Leadaxe/LxBox
source_readme_sha: 153441a8b938091f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Leadaxe/LxBox

> **Client VPN et proxy Android** fondé sur un fork de sing-box, avec routage par règles.

## Le problème
Android n'autorise qu'un VPN actif : impossible de combiner proxy, WARP et Tailscale avec leurs applications.

## Ce que ça fait vraiment
Il fait tourner plus de douze protocoles dans un seul cœur et route par application, domaine ou adresse.
Il importe des abonnements, enchaîne des sauts, répartit la charge et journalise les connexions.
La logique Flutter construit la configuration et la passe à l'hôte Android.

## Comment c'est branché
```mermaid
flowchart TD
  LIB["app/lib"] --> AND["app/android hôte VPN"]
  CONT["app/contract"] --> TEST["app/test"]
  TEST --> LIB
  SRV["public-servers-manifest.json"] --> LIB
  BUILD["scripts/build-local-apk.sh"] --> AND
```

## Essayer
Aucune commande dans le README : télécharger l'APK depuis les Releases, F-Droid ou Google Play.

## Coût et pièges
Gratuit, sans compte ni télémétrie selon l'auteur. Les serveurs restent à fournir, hors WARP.
La légalité d'usage dépend du pays.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de VPN.
Sa richesse de réglages suppose de connaître les protocoles.

## Alternatives
- SFA : client de référence de sing-box, configuré en JSON brut.
- Hiddify, NekoBox ou Karing : règles limitées à proxy, direct ou bloquer.

## Pour toi
À ignorer pour le travail, car c'est un client réseau personnel sans rapport avec la data.

