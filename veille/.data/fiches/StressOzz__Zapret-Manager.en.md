# StressOzz/Zapret-Manager

> Panel for OpenWrt routers bundling tools to get around DPI blocking.

## The problem
Installing a VPN or circumvention tool on every device is impractical, especially on TVs.

## What it actually does
Installs and configures Zapret, tunnels, a Telegram proxy, DoH and an ad blocker from the browser.
Tests strategies and can switch them automatically.
Router backups and monitoring.

## How it is wired
```mermaid
flowchart TD
  OP["utilisateur"] --> UI["LuCI / Web UI"]
  UI --> ZM["Zapret-Manager.sh"]
  ZM --> Z["Zapret"]
  ZM --> ST["Steer"]
  ST --> W["gen_WARP.sh"]
  ZM --> D["DoH et hosts"]
```

## Trying it
```bash
ssh root@192.168.1.1
sh <(wget -qO - https://raw.githubusercontent.com/StressOzz/Zapret-Manager/refs/heads/main/ZapretManager_LuCI.sh)
```

## Cost and gotchas
Recent OpenWrt; a remote script run as root. The README promotes a commercial VPN from the author.

## What it is not
Not a VPN in itself. The legality of circumvention depends on the country.

## Alternatives
- ZapretOzz: Windows version.
- zapret-openwrt: basis of the Zapret module.

## For you
Skip it: home networking and circumvention, unrelated to your job.
