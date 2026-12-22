---
schema: 1
depot: bsogulcan/another-iptv-player
source_readme_sha: 00ff82d33e4569a4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# bsogulcan/another-iptv-player

> **Lecteur IPTV libre** pour playlists Xtream Codes et M3U, sans fourniture de contenu.

## Le problème
Lire un abonnement IPTV demande un lecteur sans publicité ni pistage, avec reprise et sous-titres.

## Ce que ça fait vraiment
Lit télévision, films et séries via le moteur mpv.
Gère PiP, téléchargements hors ligne, favoris, contrôle parental.
Mémorise les pistes et les réglages de sous-titres par élément.
Se réécrit en clients natifs ; l'application Flutter d'origine est dépréciée.

## Comment c'est branché
```mermaid
flowchart TD
  SD["shared/design"] --> IOS["apps/ios"]
  SD --> AND["apps/android"]
  SDOC["shared/docs"] --> MAC["apps/macos"]
  SDOC --> TIZ["apps/tizen"]
  NEXT["docs/app Next.js"] --> COMP["docs/components"]
```

## Essayer
Aucune commande documentée : télécharger la version de sa plateforme depuis les Releases, puis saisir ses identifiants ou une playlist.

## Coût et pièges
Le service IPTV est à apporter. À n'utiliser qu'avec un fournisseur légal autorisé.
Réécriture en cours : la couverture par plateforme peut varier.

## Ce que ce n'est pas
Pas un fournisseur IPTV : n'héberge et ne distribue rien.
Aucune télémétrie ni publicité annoncées.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : application grand public sans brique utile à un travail data ou IA.

