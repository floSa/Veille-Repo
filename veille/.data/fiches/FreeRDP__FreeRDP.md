---
schema: 1
depot: FreeRDP/FreeRDP
source_readme_sha: bff17fb39c0bb72f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# FreeRDP/FreeRDP

> **Implémentation libre du protocole RDP, avec clients, serveurs et bibliothèques multiplateformes.**

## Le problème
Se connecter à un bureau Windows distant depuis Linux ou mobile exige de parler le protocole RDP de Microsoft.

## Ce que ça fait vraiment
`libfreerdp` implémente le protocole, `winpr` fournit la couche système portable. Des modules `channels` ajoutent audio, presse-papiers ou redirection de périphériques. Le code contient des clients (X11, Wayland, SDL, Android, iOS) ainsi qu'un proxy et un serveur « shadow ».

## Comment c'est branché
```mermaid
flowchart TD
  X11["client/X11 xfreerdp"] --> LIB["libfreerdp"]
  SDL["client/SDL"] --> LIB
  PROXY["server/proxy"] --> LIB
  SHADOW["server/shadow"] --> LIB
  LIB --> WP["winpr"]
  LIB --> CH["channels"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au wiki de compilation.

## Coût et pièges
Gratuit. La compilation via CMake demande des dépendances tierces (OpenSSL, FFmpeg selon les options).

## Ce que ce n'est pas
Pas un produit Microsoft, ni une application de prise en main clé en main. C'est d'abord une base protocolaire que d'autres logiciels intègrent.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile pour atteindre un poste ou un serveur Windows depuis Linux, mais sans lien avec le travail data ou ML.

