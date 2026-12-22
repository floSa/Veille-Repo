---
schema: 1
depot: StressOzz/Zapret-Manager
source_readme_sha: 4f30d29e0129e8eb
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# StressOzz/Zapret-Manager

> Panneau pour routeur OpenWrt regroupant des outils de contournement du blocage DPI.

## Le problème
Installer un VPN ou un outil de contournement sur chaque appareil est impraticable, surtout sur TV.

## Ce que ça fait vraiment
Installe et configure depuis le navigateur Zapret, des tunnels, un proxy Telegram, le DoH et un bloqueur de publicité.
Teste des stratégies et peut les changer automatiquement.
Sauvegardes et surveillance du routeur.

## Comment c'est branché
```mermaid
flowchart TD
  OP["utilisateur"] --> UI["LuCI / Web UI"]
  UI --> ZM["Zapret-Manager.sh"]
  ZM --> Z["Zapret"]
  ZM --> ST["Steer"]
  ST --> W["gen_WARP.sh"]
  ZM --> D["DoH et hosts"]
```

## Essayer
```bash
ssh root@192.168.1.1
sh <(wget -qO - https://raw.githubusercontent.com/StressOzz/Zapret-Manager/refs/heads/main/ZapretManager_LuCI.sh)
```

## Coût et pièges
OpenWrt récent ; script distant exécuté en root. Le README promeut un VPN commercial de l'auteur.

## Ce que ce n'est pas
Pas un VPN en soi. La légalité du contournement dépend du pays.

## Alternatives
- ZapretOzz : version pour Windows.
- zapret-openwrt : base du module Zapret.

## Pour toi
À ignorer : réseau domestique et contournement, sans lien avec ton métier.

