---
schema: 1
depot: RaspAP/raspap-webgui
source_readme_sha: d5a32458aa307964
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# RaspAP/raspap-webgui

> **Interface web** qui transforme un Raspberry Pi ou un appareil Debian en routeur Wi-Fi.

## Le problème
Configurer hostapd, DHCP, VPN et pare-feu à la main sur Linux prend des heures et se casse facilement. Il faut une interface unique pour piloter le point d'accès.

## Ce que ça fait vraiment
Une interface PHP écrit la configuration de hostapd, du DHCP et des VPN WireGuard, OpenVPN ou Tailscale.
Elle ajoute le blocage de publicités par DNS, le portail captif, le HTTPS et un mode pont.
Des plugins s'ajoutent par `PluginManager`, et une API Python expose certaines fonctions.
Des images Raspberry Pi OS préinstallées, un installateur et un conteneur Docker sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.php"] --> INC["includes/hostapd.php"]
  INC --> TPL["templates/hostapd/basic.php"]
  INC --> HSM["HostapdManager.php"]
  HSM --> CNF["config/hostapd.conf"]
  IDX --> PM["PluginManager.php"]
  INSL["installers/raspbian.sh"] --> CNF
  AM["api/main.py"] --> AWG["modules/wireguard.py"]
```

## Essayer
```bash
sudo apt-get update
sudo apt-get full-upgrade
sudo reboot
curl -sL https://install.raspap.com | bash
```

## Coût et pièges
Il faut un Raspberry Pi ou un appareil Debian avec une carte Wi-Fi. Les identifiants par défaut (`admin` / `secret`, mot de passe Wi-Fi `ChangeMe`) sont à changer dès l'installation. L'installation passe par un script téléchargé puis exécuté.

## Ce que ce n'est pas
Ce n'est pas un système d'exploitation de routeur dédié : il se pose par-dessus Debian. Le mode par défaut est un point d'accès routé, le mode pont se règle à part.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Sans intérêt direct pour la data ou l'IA, à garder seulement si tu montes un réseau isolé pour un banc d'essai ou un projet embarqué.

