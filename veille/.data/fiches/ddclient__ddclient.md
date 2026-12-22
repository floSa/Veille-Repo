---
schema: 1
depot: ddclient/ddclient
source_readme_sha: d5a1b711c9d3b36a
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ddclient/ddclient

> **Client Perl de mise à jour DNS dynamique**, pour héberger un service sur une adresse changeante.

## Le problème
Quand l'adresse IP publique change, le nom de domaine pointe dans le vide.

## Ce que ça fait vraiment
Trouve l'IP (interface, routeur, site web) puis appelle l'API du fournisseur DNS.
Tourne en démon, par cron ou à chaque renouvellement réseau.

## Comment c'est branché
```mermaid
flowchart TD
  AG["autogen"] --> CA["configure.ac"]
  CA --> DI["ddclient.in"]
  SY["systemd service"] --> DI
  CR["cron.d"] --> DI
  PC["t/protocol_cloudflare.pl"] --> DI
  PC --> HT["Fake/HTTPD.pm"]
```

## Essayer
```bash
./autogen
./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var
make
sudo make install
```

## Coût et pièges
Perl 5.10.1 et compte chez un fournisseur compatible. La version 4 déplace le fichier de configuration ; un paquet de la distribution est plus simple.

## Ce que ce n'est pas
Pas un serveur DNS ni un tunnel : il ne contourne pas un NAT.

## Alternatives
Le README évoque des alternatives, mais leurs noms ne figurent pas dans l'extrait.

## Pour toi
À ignorer au travail, où l'adresse est fixe ou gérée par le cloud ; utile seulement pour un serveur à domicile.

