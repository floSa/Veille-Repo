---
schema: 1
depot: RixyPow/netzapret
source_readme_sha: a1e2119696058db9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# RixyPow/netzapret

> **Application Windows qui rétablit l'accès à des services bridés, avec VPN sélectif.**

## Le problème
En Russie, des services sont ralentis ou bloqués, et un VPN global casse banques et portails administratifs.

## Ce que ça fait vraiment
Combine désynchronisation de paquets (Zapret 2) et tunnel sing-box avec un routage par service. Inclut DNS chiffré, proxy Telegram, diagnostics et serveur MCP pour agents IA. Interface en russe.

## Comment c'est branché
```mermaid
flowchart TD
  IN["NetZapret.Installer"] --> GU["NetZapret.Gui"]
  GU --> SU["NetZapret.Supervisor"]
  SU --> ZA["NetZapret.Zapret"]
  SU --> PR["NetZapret.Proxy"]
  SB["NetZapret.Subscriptions"] --> PR
  CF["config/catalog.yaml"] --> ZA
  ZA --> CO["NetZapret.Core"]
```

## Essayer
Aucune commande documentée : installateur ou archive ZIP depuis les Releases.

## Coût et pièges
Droits administrateur et pilote WinDivert, parfois signalé par les antivirus. L'installateur télécharge la version à jour. Vérifie la légalité de l'usage dans ton pays.

## Ce que ce n'est pas
Pas un VPN complet : l'abonnement reste à fournir. Windows 10 et 11 seulement.

## Alternatives
- GoodbyeDPI : cité comme reposant sur le même pilote.
- bol-van/zapret2 : le moteur seul, sans interface.

## Pour toi
À ignorer : utilité liée à la censure russe, sans rapport avec la data ou l'IA au-delà du serveur MCP.

