---
schema: 1
depot: Ysurac/openmptcprouter
source_readme_sha: d3761ddc52a46f26
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Ysurac/openmptcprouter

> **Firmware de routeur** qui agrège plusieurs accès internet et les termine sur un VPS.

## Le problème
Une seule liaison internet limite le débit et la continuité de service.

## Ce que ça fait vraiment
Système basé sur OpenWrt qui agrège ou bascule entre fibre, DSL et 4G/5G par MPTCP.
Trafic chiffré vers un VPS, avec adresse IP publique dédiée.
MLVPN et Glorytun sont aussi pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  O["Opérateur"] --> F["Firmware OMR"]
  F --> W["Liens WAN"]
  F --> M["MPTCP"]
  M --> T["Tunnel chiffré"]
  T --> V["VPS"]
```

## Essayer
```bash
gunzip omr-*.img.gz
dd bs=4M if=omr-*.img of=/dev/sdX conv=fsync
```

## Coût et pièges
VPS à payer, plus le matériel de routage.
`dd` sur le mauvais disque efface les données.

## Ce que ce n'est pas
Ce n'est pas un simple logiciel de PC : il faut dédier un routeur.
Le script côté VPS est dans un dépôt séparé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf besoin réseau à domicile : rien pour un profil data ou IA.

