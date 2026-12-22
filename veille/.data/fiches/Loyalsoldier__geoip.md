---
schema: 1
depot: Loyalsoldier/geoip
source_readme_sha: c94993a0aa4d2669
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Loyalsoldier/geoip

> **Fichiers GeoIP régénérés chaque semaine** en plusieurs formats, avec l'outil pour les personnaliser.

## Le problème
Chaque logiciel de routage attend son propre format de base IP par pays.

## Ce que ça fait vraiment
Publie chaque jeudi des fichiers dat, mmdb, SRS, MRS, Clash, Surge et listes Nginx.
Part de MaxMind GeoLite2 et remplace les plages de Chine continentale.
Ajoute des catégories par fournisseur (Cloudflare, Google, Telegram, Tor).
Un outil Go en ligne de commande convertit et compose ses propres fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config.json"] --> CONV["convert.go"]
  CONV --> INST["lib/instance.go"]
  IN["maxmind_country_csv_in.go"] --> CONT["lib/container.go"]
  INST --> CONT
  CONT --> DAT["dat_out.go"]
  CONT --> SRS["srs_out.go"]
  CONT --> MRS["mrs_out.go"]
```

## Essayer
Aucune commande d'installation dans la partie lue du README : les fichiers se téléchargent depuis la branche `release`, par exemple `https://raw.githubusercontent.com/Loyalsoldier/geoip/release/Country.mmdb`.

## Coût et pièges
Gratuit, sous CC-BY-SA-4.0 (partage à l'identique). `Country.mmdb` est moins précis par pays que `Country-without-asn.mmdb`.

## Ce que ce n'est pas
Ce n'est pas une géolocalisation fine : granularité pays ou fournisseur.
Ce ne sont pas les données officielles MaxMind, qui sont modifiées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : pensé pour le routage de proxys ; pour enrichir des logs, les fichiers GeoLite2 officiels évitent les modifications.

