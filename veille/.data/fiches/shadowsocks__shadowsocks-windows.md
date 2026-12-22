---
schema: 1
depot: shadowsocks/shadowsocks-windows
source_readme_sha: 39dd10c0f66b7bcc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# shadowsocks/shadowsocks-windows

> **Le client Windows du proxy chiffré Shadowsocks, avec règles PAC et mode global.**

## Le problème
Faire passer les applications Windows par un serveur Shadowsocks exige un client local.
Choisir quels sites passent par le tunnel demande des règles à entretenir.

## Ce que ça fait vraiment
Un menu de barre des tâches gère les serveurs et le proxy système.
Un écouteur local reçoit le trafic SOCKS ou HTTP, qu'un relais chiffre et envoie au serveur.
Les règles PAC sont générées depuis la base geosite, avec règles utilisateur, bascule automatique de serveur, UDP et plugins.

## Comment c'est branché
```mermaid
flowchart TD
  M["MenuViewController.cs"] --> C["ShadowsocksController.cs"]
  C --> L["Listener.cs"]
  L --> T["TCPRelay.cs"]
  L --> U["UDPRelay.cs"]
  T --> E["AEADEncryptor.cs"]
  C --> P["PACDaemon.cs"]
```

## Essayer
Aucune commande d'installation : télécharger la release.
```bash
netsh winhttp import proxy source=ie
```

## Coût et pièges
Il faut un serveur Shadowsocks, plus .NET Framework 4.8 et le redistribuable Visual C++ 2015 (x86).
L'usage peut être encadré par la loi ou la politique réseau.

## Ce que ce n'est pas
Pas un VPN complet : en UDP, il faut un outil comme SocksCap ou ProxyCap.
Aucun serveur n'est fourni. Le dernier push date de janvier 2025.

## Alternatives
- SwitchyOmega : cité pour piloter plusieurs instances, en complément plutôt qu'en remplacement.

## Pour toi
À ignorer : outil réseau Windows sans lien avec la data ou le MLOps, et peu actif.

