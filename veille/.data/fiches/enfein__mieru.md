---
schema: 1
depot: enfein/mieru
source_readme_sha: 431826abb8d34f31
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# enfein/mieru

> **Proxy chiffré** client et serveur, conçu pour résister à la détection du grand pare-feu chinois.

## Le problème
Les proxys courants sont repérés par l'analyse de trafic ou le sondage actif.

## Ce que ça fait vraiment
Deux binaires : `mieru` côté client, `mita` côté serveur, avec interfaces SOCKS5, HTTP et HTTPS.
Chiffrement XChaCha20-Poly1305, bourrage aléatoire et détection de rejeu.
Sans TLS ni nom de domaine, plusieurs utilisateurs par serveur.

## Comment c'est branché
```mermaid
flowchart TD
  C["cmd/mieru"] --> CTL["pkg/appctl"]
  S["cmd/mita"] --> CTL
  CTL --> SK["pkg/socks5"]
  CTL --> SES["pkg/protocol session et mux"]
  SES --> UN["underlay TCP et UDP"]
  UN --> CI["pkg/cipher"]
  UN --> RP["pkg/replay"]
```

## Essayer
Aucune commande dans le README, qui renvoie aux guides d'installation serveur et client.

## Coût et pièges
Il faut louer un serveur hors de la zone filtrée. Les clés dépendent de l'heure système : horloges à synchroniser.

## Ce que ce n'est pas
Ce n'est pas un VPN complet ni une garantie d'anonymat. Licence GPL-3.0.

## Alternatives
- mihomo : logiciel serveur tiers compatible.
- enfein/mbox : dérivé de sing-box, côté serveur.

## Pour toi
À ignorer, car c'est du contournement de censure réseau, hors périmètre data et IA.

