---
schema: 1
depot: nikkinikki-org/OpenWrt-nikki
source_readme_sha: bc61615a730c2809
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# nikkinikki-org/OpenWrt-nikki

> **Proxy transparent** basé sur Mihomo, empaqueté pour les routeurs OpenWrt.

## Le problème
Configurer un proxy transparent sur un routeur demande de gérer à la main routage et règles nftables.

## Ce que ça fait vraiment
Fusionne le profil avec `mixin.yaml`, lance mihomo, pose les règles de routage et de nftables.
Redirect, TPROXY ou TUN en IPv4 et IPv6, contrôle d'accès, redémarrage programmé.
Interface LuCI avec éditeur de profil.

## Comment c'est branché
```mermaid
flowchart TD
  feed["feed.sh"] --> pkg["nikki/Makefile"]
  install["install.sh"] --> pkg
  core["mihomo-meta/Makefile"] --> pkg
  pkg --> files["nikki/files mixin.yaml"]
  pkg --> luci["luci-app-nikki"]
```

## Essayer
```bash
wget -O - https://github.com/nikkinikki-org/OpenWrt-nikki/raw/refs/heads/main/feed.sh | ash
opkg install nikki
opkg install luci-app-nikki
```

## Coût et pièges
Routeur OpenWrt 24.10 ou plus, noyau 5.13 et firewall4. Les scripts sont exécutés directement depuis le réseau : les lire avant.

## Ce que ce n'est pas
Ce n'est pas un service VPN : aucun serveur ni profil n'est fourni.
L'usage des proxys peut être encadré selon le pays ou le réseau d'entreprise.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est de l'administration de routeur, sans rapport avec la data ou l'IA.

