---
schema: 1
depot: bjdgyc/anylink
source_readme_sha: 61b2c4b31133e5cc
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# bjdgyc/anylink

> Serveur VPN SSL d'entreprise compatible AnyConnect et OpenConnect, avec console d'administration.

## Le problème
Donner un accès distant au réseau interne avec gestion des utilisateurs demande une infrastructure.

## Ce que ça fait vraiment
Tunnels TLS et DTLS, modes tun ou macvtap, groupes, politiques, TOTP, LDAP, RADIUS.
Audit d'activité et limitation de débit.
Base sqlite3, MySQL, PostgreSQL ou MSSQL.

## Comment c'est branché
```mermaid
flowchart TD
  M["server/main.go"] --> A["admin/server.go"]
  M --> H["handler/server.go"]
  A --> DB["dbdata"]
  H --> DB
  H --> L["link_cstp, link_dtls, link_tun"]
  L --> S["sessdata"]
```

## Essayer
```bash
docker pull bjdgyc/anylink:latest
docker run -itd --name anylink --privileged -p 443:443 -p 8800:8800 -p 443:443/udp --restart=always bjdgyc/anylink
```

## Coût et pièges
Changer le compte par défaut admin / 123456. Certificat TLS requis en production ; iptables et tun nécessaires. Documentation en chinois.

## Ce que ce n'est pas
Pas un audit de sécurité ni un support garanti.

## Alternatives
- RemLink : version présentée comme améliorée d'AnyLink.
- ocserv : inspiration citée pour le protocole.

## Pour toi
À surveiller si une équipe a besoin d'un accès distant aux serveurs de calcul, après revue de sécurité.

