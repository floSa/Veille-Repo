---
schema: 1
depot: p4gefau1t/trojan-go
source_readme_sha: 82712ee7226d60ae
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# p4gefau1t/trojan-go

> **Proxy Trojan en Go, client et serveur, pour passer des réseaux filtrés par TLS.**

## Le problème
Sur un réseau censuré, un proxy ordinaire est repéré et bloqué. Il faut un trafic qui ressemble à du TLS normal.

## Ce que ça fait vraiment
Implémente le protocole Trojan, compatible avec l'original, avec multiplexage, transport WebSocket via CDN, routage local ou distant, second chiffrement AEAD et plugins de transport. Il peut suivre usage et quotas dans MySQL et expose une API gRPC.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.go"] --> cfg["config/config.go"]
  cfg --> proxy["proxy/proxy.go"]
  proxy --> stack["proxy/stack.go"]
  stack --> trojan["tunnel/trojan"]
  trojan --> tls["tunnel/tls"]
  trojan --> ws["tunnel/websocket"]
  api["api/service/server.go"] --> mysql["statistic/mysql/mysql.go"]
```

## Essayer
```bash
sudo ./trojan-go -server -remote 127.0.0.1:80 -local 0.0.0.0:443 -key ./your_key.key -cert ./your_cert.crt -password your_password
./trojan-go -client -remote example.com:443 -local 127.0.0.1:1080 -password your_password
```

## Coût et pièges
Il faut un serveur, un domaine et un certificat. GPL-3.0. Dernier push en juillet 2024 ; l'usage de ce type d'outil peut être encadré selon le pays ou l'employeur.

## Ce que ce n'est pas
Pas un VPN clé en main ni une garantie d'anonymat. Les extensions (mux, WebSocket) cassent la compatibilité avec Trojan.

## Alternatives
- Trojan : le protocole d'origine, cité par le README.
- V2Fly : projet cité dans les remerciements.

## Pour toi
À ignorer : sans lien avec ton métier et peu maintenu depuis plus de deux ans.

