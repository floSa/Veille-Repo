---
schema: 1
depot: aiyakuaile/easy_tv_live
source_readme_sha: 4a3a2d66044d7e5e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# aiyakuaile/easy_tv_live

> **Lecteur IPTV** multiplateforme, téléphones et télévisions Android, pour lire des listes m3u.

## Le problème
Les téléviseurs et mobiles n'ont pas de lecteur simple pour des listes de chaînes personnelles.
La télécommande rend la saisie pénible.

## Ce que ça fait vraiment
Il lit des sources m3u et txt, fusionne et groupe les chaînes, affiche le guide des programmes.
Il gère l'authentification Basic, un User-Agent personnalisé et une configuration distante.
Des sources par défaut viennent d'IPTV-ORG, synchronisées deux fois par jour.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> HP["live_home_page.dart"]
  M --> TV["lib/tv/tv_page.dart"]
  HP --> SUB["subscribe_page.dart"]
  SUB --> M3U["m3u_util.dart"]
  M3U --> HTTP["http_util.dart"]
  HP --> EPG["epg_util.dart"]
```

## Essayer
Aucune commande documentée : installer les binaires publiés.

## Coût et pièges
Gratuit. La version 3 exige Android 7, iOS 15.6 ou macOS 11. L'IPA iOS doit être signée soi-même, et la disponibilité des chaînes n'est pas garantie.

## Ce que ce n'est pas
Pas un fournisseur de contenu ni de droits de diffusion.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est un lecteur de télévision sans intérêt pour un profil data ou IA.

