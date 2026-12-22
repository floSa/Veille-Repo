---
schema: 1
depot: Fanju6/NetProxy-Magisk
source_readme_sha: 5e3f4680e40f7466
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Fanju6/NetProxy-Magisk

> **Module de proxy transparent** système pour Android rooté, fondé sur sing-box.

## Le problème
Faire passer tout le trafic d'un Android par un proxy, avec des règles par application, ne se fait pas sans accès root.

## Ce que ça fait vraiment
Capte TCP, UDP et DNS par eBPF ou TUN, y compris le partage de connexion.
Importe des nœuds et abonnements, teste leur débit, choisit automatiquement ou à la main.
Listes noire et blanche par application, bascule selon le Wi-Fi, gestion par application, WebUI ou CLI.

## Comment c'est branché
```mermaid
flowchart TD
  AND["src/android/ gestionnaire"] --> MOD["src/module/"]
  MOD --> NAT["src/native/ Go"]
  WUI["src/webui/"] --> NAT
  AG["AGENTS.md contrats"] --> NAT
  TST["tests/"] --> MOD
```

## Essayer
Aucune commande documentée : télécharger le zip `NetProxy` depuis Releases, le flasher dans Magisk, KernelSU ou APatch, puis importer des nœuds.

## Coût et pièges
Android arm64 rooté obligatoire. Les serveurs proxy sont à fournir soi-même.
Le mode eBPF dépend des capacités de l'appareil.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de VPN ou de nœuds.
Ce n'est pas utilisable sans root.

## Alternatives
reF1nd/sing-box : le cœur proxy utilisé, pour le configurer directement.
SagerNet/sing-box : le projet amont, hors Android ou sans module.

## Pour toi
À ignorer, car c'est un outil réseau pour téléphone rooté, hors du champ data et IA.

