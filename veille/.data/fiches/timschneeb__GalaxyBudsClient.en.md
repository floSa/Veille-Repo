# timschneeb/GalaxyBudsClient

> **Unofficial manager** for Samsung Galaxy Buds earbuds on computers.

## The problem
The official application targets Android and does not show everything the earbuds can do.

## What it actually does
Configures the earbuds: detailed battery, diagnostics, touch actions, firmware flashing on some models.
Communicates over RFCOMM with a reverse-engineered protocol; one Bluetooth implementation per system.

## How it is wired
```mermaid
flowchart TD
  ui["GalaxyBudsClient/Interface"] --> msg["GalaxyBudsClient/Message"]
  msg --> plat["Platform/Interfaces"]
  plat --> win["Platform.Windows"]
  plat --> lin["Platform.Linux"]
  plat --> osx["Platform.OSX"]
  gen["GalaxyBudsClient.Generators"] --> msg
```

## Trying it
```bash
flatpak install me.timschneeberger.GalaxyBudsClient
yay -S galaxybudsclient-bin
winget install timschneeb.GalaxyBudsClient
```

## Cost and gotchas
Free on computers; the Android version is paid. The Flatpak is sandboxed and does not autostart on its own.

## What it is not
Not affiliated with Samsung. Flashing firmware carries a risk for the earbuds.

## Alternatives
None named in the README.

## For you
Skip it: an audio hardware utility, only interesting if you own these earbuds.
