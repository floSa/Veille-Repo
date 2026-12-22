---
schema: 1
depot: msasanmh/DNSveil
source_readme_sha: d27330e588bcf5ee
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# msasanmh/DNSveil

> **Client DNS chiffré Windows** avec proxy local contre les blocages par SNI ou DNS.

## Le problème
Un DNS en clair se lit et se filtre, et certains réseaux bloquent des sites par DNS ou SNI.

## Ce que ça fait vraiment
Teste des serveurs DoH, DoT et DNSCrypt, puis applique le plus rapide à la carte réseau.
Sert un DNS et un proxy locaux avec fragmentation ou faux SNI.
Règles par domaine dans un fichier texte.

## Comment c'est branché
```mermaid
flowchart TD
  UI["DNSveil MainWindow"] --> SC["ScanDns.cs"]
  UI --> NIC["SetDnsOnNic.cs"]
  SC --> DOH["DoHClient.cs"]
  SRV["MsmhAgnosticServer.cs"] --> DOH
  SRV --> PT["ProxyTunnel.cs"]
  PT --> FR["Fragment.cs"]
```

## Essayer
Aucune commande documentée : installer les deux runtimes .NET 6 puis télécharger la dernière version.

## Coût et pièges
.NET 6 n'est plus maintenu. L'option de déchiffrement SSL installe un certificat racine auto-signé.
Des antivirus signalent WinDivert.

## Ce que ce n'est pas
Ce n'est pas un VPN : ton adresse IP reste visible.
Ce n'est pas multiplateforme.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car installer un certificat racine pour du réseau grand public n'apporte rien à un travail data.

