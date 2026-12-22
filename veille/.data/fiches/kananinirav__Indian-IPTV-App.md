---
schema: 1
depot: kananinirav/Indian-IPTV-App
source_readme_sha: 6b00373125e40b36
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kananinirav/Indian-IPTV-App

> **Application Android et Android TV de lecture de chaînes indiennes en direct via flux M3U.**

## Le problème
Regarder des chaînes indiennes en direct demande de rassembler des listes de flux et un lecteur adapté au mobile ou à la télé.

## Ce que ça fait vraiment
Lecteur Flutter qui charge plus de 500 chaînes depuis `data/streams.csv`, les liste, permet de chercher, puis lit le flux choisi en plein écran. Il n'héberge aucun contenu : tous les flux viennent de tiers. Des APK sont proposés dans les releases.

## Comment c'est branché
```mermaid
flowchart TD
  CSV["data/streams.csv"] --> PROV["channels_provider.dart"]
  MOD["channel.dart"] --> PROV
  MAIN["lib/main.dart"] --> HOME["screens/home.dart"]
  HOME --> PROV
  HOME --> PLAYER["screens/player.dart"]
  PLAYER --> SRC["stream_source.dart"]
```

## Essayer
Aucune commande documentée : le README renvoie au téléchargement de l'APK mobile ou Android TV depuis les releases.

## Coût et pièges
Gratuit. La légalité et la disponibilité des flux tiers ne sont pas garanties ; le README déconseille une publication sur le Play Store.

## Ce que ce n'est pas
Ce n'est pas un service de télévision ni un fournisseur de contenu. Rien ne garantit que les flux restent actifs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un lecteur grand public aux flux d'origine incertaine, sans lien avec un travail data ou MLOps.

