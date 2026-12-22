# RaspAP/raspap-webgui

> **Web interface** that turns a Raspberry Pi or a Debian device into a Wi-Fi router.

## The problem
Configuring hostapd, DHCP, VPN and firewall by hand on Linux takes hours and breaks easily. A single interface is needed to drive the access point.

## What it actually does
A PHP interface writes the configuration of hostapd, DHCP and the WireGuard, OpenVPN or Tailscale VPNs.
It adds DNS-based ad blocking, captive portal, HTTPS and a bridge mode.
Plugins are added through `PluginManager`, and a Python API exposes some functions.
Preinstalled Raspberry Pi OS images, an installer and a Docker container are provided.

## How it is wired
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

## Trying it
```bash
sudo apt-get update
sudo apt-get full-upgrade
sudo reboot
curl -sL https://install.raspap.com | bash
```

## Cost and gotchas
You need a Raspberry Pi or a Debian device with a Wi-Fi card. The default credentials (`admin` / `secret`, Wi-Fi password `ChangeMe`) must be changed right at installation. Installation goes through a script that is downloaded then executed.

## What it is not
It is not a dedicated router operating system: it sits on top of Debian. The default mode is a routed access point, bridge mode is configured separately.

## Alternatives
No alternative named in the README.

## For you
No direct interest for data or AI, worth keeping only if you set up an isolated network for a test bench or an embedded project.
