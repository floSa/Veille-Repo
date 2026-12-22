---
schema: 1
depot: xjasonlyu/tun2socks
source_readme_sha: 2df91e491d0ebbae
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# xjasonlyu/tun2socks

> **Redirige tout le trafic** d'une interface TUN vers un proxy, sous Linux, macOS, Windows et BSD.

## Le problème
Beaucoup d'applications ignorent les réglages de proxy ; impossible de les faire passer par lui une à une.

## Ce que ça fait vraiment
Ouvre un périphérique TUN, reconstitue les flux TCP et UDP avec la pile gVisor, puis les envoie vers un proxy HTTP, SOCKS, Shadowsocks, SSH ou relay. Peut servir de passerelle niveau 3 pour d'autres machines ; IPv6 pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.go"] --> eng["engine/engine.go"]
  eng --> tun["device/tun/tun.go"]
  tun --> stack["stack.go"]
  stack --> tunnel["tunnel/tunnel.go"]
  tunnel --> proxy["proxy/proxy.go"]
  eng --> api["restapi/server.go"]
```

## Essayer
Aucune commande dans le README ; installation et démarrage rapide sont sur le wiki.

## Coût et pièges
Gratuit ; il faut un proxy existant et des droits pour créer l'interface et modifier le routage.

## Ce que ce n'est pas
Pas un proxy ni un VPN chiffrant par lui-même. L'affirmation de performance « dans tous les scénarios » est à vérifier.

## Alternatives
Aucune nommée comme substitut dans le README.

## Pour toi
À surveiller : pratique pour faire sortir un job ou un conteneur récalcitrant par un proxy d'entreprise.

