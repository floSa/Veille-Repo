---
schema: 1
depot: leekleak/traffic-light
source_readme_sha: 46d8925d20548c16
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

# leekleak/traffic-light

> **Application Android** de suivi de consommation réseau et de forfait, sans collecte de données.

## Le problème
Les réglages Android suivent mal un forfait, surtout avec plusieurs cartes SIM.

## Ce que ça fait vraiment
Suit le forfait, affiche widgets et indicateur dans la barre d'état, et conserve un historique. Trois variantes : Full, Play (sans Shizuku) et Lite (sans Shizuku, iPerf3 ni permission Internet).

## Comment c'est branché
```mermaid
flowchart TD
  AP["app/src/"] --> CO["core/src/"]
  AP --> IP["iperfIntegration/"]
  AP --> SH["shizukuIntegration/"]
  CO --> SC["app/schemas/"]
  BP["baselineprofile/"] --> AP
```

## Essayer
Aucune commande documentée ; télécharger une des trois variantes.

## Coût et pièges
Gratuit. Le suivi multi-SIM de la version complète passe par Shizuku, à configurer. Les contributions générées par LLM sont fortement déconseillées.

## Ce que ce n'est pas
Ni un pare-feu ni un analyseur de paquets : elle mesure des volumes.

## Alternatives
Aucune citée dans le README comme remplaçante ; il dit s'inspirer d'Internet Speed Meter et de GlassWire.

## Pour toi
À ignorer pour la veille métier, c'est un utilitaire personnel de téléphone.

