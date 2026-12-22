---
schema: 1
depot: p1neappleXpress/OpenFlux
source_readme_sha: ba93c63509bd28cd
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# p1neappleXpress/OpenFlux

> Tunnel TCP en Go faisant transiter le trafic par des services de documents et messagerie tiers.

## Le problème
Étude réseau : faire passer un flux à travers des canaux applicatifs détournés.
L'auteur le présente comme un outil de recherche.

## Ce que ça fait vraiment
Un client (utun ou SOCKS5) encapsule les paquets, groupés et compressés en zstd, dans un transport (Yandex Docs, Volga, MAX, Cups, Mail.ru).
Un nœud de sortie les transmet en L3 (Linux, root) ou via un proxy gVisor L4.
Chiffrement AES-256-GCM optionnel.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.go"] --> mgr["transport manager"]
  mgr --> ses["session.go"]
  ses --> codec["batched.go"]
  main --> socks["socks5.go"]
  ses --> exit["exit.go"]
  exit --> l3["l3.go"]
  exit --> l4["tunnel.go (gVisor)"]
```

## Essayer
```bash
go mod tidy
go build -o openflux .
./openflux --role=exit --mode=l4 --transport=yandex --url="YOUR_YANDEX_DOC_URL"
./openflux --role=client --inbound=socks5 --transport=yandex --url="YOUR_YANDEX_DOC_URL" --socks5=:1080
```

## Coût et pièges
VPS pour le nœud de sortie, root pour le mode L3 avec règle iptables sur les RST. Sans clé, le trafic n'est pas chiffré par l'outil.
Les transports dépendent de services tiers qui peuvent couper l'accès.

## Ce que ce n'est pas
Pas un VPN garanti ni audité. L'usage pour contourner des restrictions peut violer la loi ou les conditions des plateformes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : le détournement de services tiers est juridiquement risqué et hors de ton périmètre.

