---
schema: 1
depot: asbru-cm/asbru-cm
source_readme_sha: b548c0c6d2620442
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# asbru-cm/asbru-cm

> **Gestionnaire de connexions distantes** graphique pour administrer des machines sous Linux.

## Le problème
Multiplier les sessions SSH et RDP à la main fait perdre du temps et des réglages.

## Ce que ça fait vraiment
Range et lance SSH, SFTP, RDP et autres dans des terminaux à onglets.
Macros, scripts Expect, tunnels, connexions en grappe, KeePassXC et Wake-on-LAN.
Fork de PAC Manager en Perl et GTK3.

## Comment c'est branché
```mermaid
flowchart TD
  L["asbru-cm"] --> M["PACMain.pm"]
  M --> T["PACTerminal.pm"]
  M --> C["PACConfig.pm"]
  T --> CONN["asbru_conn"]
  CONN --> SSH["PACMethod_ssh.pm"]
  C --> KP["PACKeePass.pm"]
```

## Essayer
```bash
curl -1sLf 'https://dl.cloudsmith.io/public/asbru-cm/release/cfg/setup/bash.deb.sh' | sudo -E bash
sudo apt-get install asbru-cm
```

## Coût et pièges
L'installation exécute un script distant avec sudo : à relire avant.
Sous Windows, il faut WSL.

## Ce que ce n'est pas
Ce n'est pas un outil d'orchestration de parc.

## Alternatives
Aucune citée comme remplaçante ; PAC Manager est l'ancêtre abandonné.

## Pour toi
À envisager si tu gères à la main plusieurs serveurs GPU depuis un poste Linux.

