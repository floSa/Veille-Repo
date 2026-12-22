---
schema: 1
depot: TechnitiumSoftware/DnsServer
source_readme_sha: bc042cb4c9bfcf2f
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# TechnitiumSoftware/DnsServer

> **Serveur DNS auto-hébergé, autoritaire et récursif**, avec console web et blocage de domaines.

## Le problème
Le DNS du fournisseur voit les sites visités et peut rediriger ; rien ne filtre le réseau entier.

## Ce que ça fait vraiment
Résout et héberge des zones, chiffre via DoT, DoH et DoQ, bloque par listes, valide DNSSEC.
Ajoute DHCP, clustering, SSO OIDC, API HTTP et applications chargeables pour des réponses personnalisées.

## Comment c'est branché
```mermaid
flowchart TD
  APP["DnsServerApp/Program.cs"] --> WEB["DnsWebService.cs"]
  WEB --> DNS["Dns/DnsServer.cs"]
  WEB --> AUTH["AuthManager.cs"]
  WEB --> DHCP["DhcpServer.cs"]
  DNS --> CACHE["CacheZoneManager.cs"]
  DNS --> APPM["DnsApplicationManager.cs"]
```

## Essayer
Aucune commande dans le README : installateur Windows, application portable .NET 10, image Docker Hub avec `docker-compose.yml`.

## Coût et pièges
Gratuit. Il devient le point unique de résolution : une panne coupe le réseau.
Ne pas exposer en résolveur ouvert sur Internet.

## Ce que ce n'est pas
Ce n'est pas un VPN : il ne masque pas l'adresse IP.
La GPL-3.0 contraint les redistributions modifiées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique pour un homelab MLOps qui veut des noms internes et une API, sans rapport direct avec les modèles.

