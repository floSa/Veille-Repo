---
schema: 1
depot: 233boy/v2ray
source_readme_sha: 20101ddccf750ebf
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# 233boy/v2ray

> **Script** d'installation et d'administration d'un serveur proxy V2Ray sur Linux.

## Le problème
Configurer V2Ray, les protocoles et le TLS à la main est long et source d'erreurs.

## Ce que ça fait vraiment
Installe le service et gère les configurations par une commande `v2ray`.
Prend en charge VMess, VLESS, Trojan et Shadowsocks, avec TLS automatique via Caddy.
Active BBR, bloque BitTorrent et les IP chinoises.

## Comment c'est branché
```mermaid
flowchart TD
  I["install.sh"] --> D["download.sh"]
  I --> S["systemd.sh"]
  M["v2ray.sh"] --> N["init.sh"]
  N --> C["core.sh"]
  C --> CA["caddy.sh"]
  C --> DN["dns.sh"]
```

## Essayer
```bash
v2ray help
v2ray add
v2ray status
```
L'installation est renvoyée au tutoriel externe.

## Coût et pièges
Serveur loué à ta charge. `del` supprime sans confirmation. Usage de proxy parfois réglementé selon le pays.

## Ce que ce n'est pas
Pas un fournisseur de VPN. Documentation en chinois.
Un script exécuté en root : le lire avant.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Infrastructure de proxy sans rapport avec la data ; inutile sans besoin de contournement réseau.

