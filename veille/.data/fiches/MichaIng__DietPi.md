---
schema: 1
depot: MichaIng/DietPi
source_readme_sha: bc43259a76cbace5
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# MichaIng/DietPi

> **Système Debian allégé** pour cartes mono-puce, avec installation de logiciels par menus.

## Le problème
Configurer un Raspberry Pi ou une carte voisine pour héberger des services demande installation, réglages et démarrage à la main.

## Ce que ça fait vraiment
Fournit des menus : `dietpi-software` installe et configure des applications (Docker, K3s, Grafana, Pi-hole, Home Assistant et beaucoup d'autres), `dietpi-services` règle leurs priorités, `dietpi-update` met à jour sans réimager. `dietpi.txt` automatise toute l'installation.

## Comment c'est branché
```mermaid
flowchart TD
  TXT["dietpi.txt"] --> FB["dietpi-firstboot.service"]
  FB --> PRE["dietpi/preboot"]
  PRE --> POST["dietpi/postboot"]
  SW["dietpi-software"] --> GL["dietpi-globals"]
  SW --> CNF[".conf/"]
  UP["dietpi-update"] --> PT[".update/patches"]
```

## Essayer
Aucune commande d'installation dans le README. Après installation : `dietpi-software`, `dietpi-services`, `dietpi-update`.

## Coût et pièges
Gratuit, mais il faut le matériel et flasher une image. Scripts Bash sous GPL-2.0. Les logiciels installés gardent leurs propres licences.

## Ce que ce n'est pas
Ce n'est pas une distribution indépendante : c'est Debian avec des scripts. Pas un orchestrateur de parc.

## Alternatives
Aucune nommée comme remplaçante ; Armbian figure parmi les sources utilisées.

## Pour toi
Intéressant pour un petit laboratoire domestique (K3s, supervision, automatisation), sans effet sur ton travail de modélisation.

