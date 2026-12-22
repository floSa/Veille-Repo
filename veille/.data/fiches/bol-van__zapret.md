---
schema: 1
depot: bol-van/zapret
source_readme_sha: a093c21b879ef50f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# bol-van/zapret

> **Outil anti-censure** qui perturbe l'inspection de paquets, surtout sur routeurs OpenWrt, sans serveur tiers.

## Le problème
Des fournisseurs d'accès bloquent ou ralentissent des sites en inspectant le trafic (DPI).

## Ce que ça fait vraiment
Modifie les connexions pour que le filtre ne reconnaisse pas les requêtes.
`nfqws` traite les paquets via NFQUEUE ; `tpws` agit en proxy transparent TCP.
Des listes de domaines et d'adresses limitent le traitement, avec `mdig` et `ip2net` pour les préparer.
Vise Linux et OpenWrt, avec FreeBSD, OpenBSD, Windows et macOS partiel.

## Comment c'est branché
```mermaid
flowchart TD
  NET["Trafic client"] --> FW["iptables / nftables"]
  FW --> NF["nfq/nfqws.c"]
  FW --> TP["tpws/tpws.c"]
  CF["config.default"] --> FW
  INIT["init.d"] --> NF
  MD["mdig"] --> CF
  IP["ip2net"] --> CF
```

## Essayer
Aucune commande d'installation dans l'extrait de README ; il renvoie au guide de démarrage rapide.

## Coût et pièges
Gratuit, mais aucune licence déclarée. Réglages à adapter par fournisseur, droits root. Contourner un filtrage peut être illégal ou interdit par ton employeur.

## Ce que ce n'est pas
Pas un VPN : il ne chiffre pas et ne masque pas ton adresse.
Version en fin de vie : correctifs seulement, et inefficace contre le blocage par IP.

## Alternatives
- zapret2 : la version actuelle annoncée par l'auteur.

## Pour toi
À ignorer, car le sujet est le contournement de filtrage réseau, sans rapport avec la data ou le MLOps, sur une branche abandonnée.

