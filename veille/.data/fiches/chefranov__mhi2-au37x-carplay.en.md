# chefranov/mhi2-au37x-carplay

> **CarPlay patches** for Audi MHI2 head units, showing the map and guidance on the digital instrument cluster.

## The problem
On these Audis, CarPlay does not appear on the Virtual Cockpit.

## What it actually does
Adds the map, guidance, cover art, a phone tab, the touchpad and parking sensors.
Installs prebuilt binaries via SD card or network cable.
Checks the firmware version before any modification.

## How it is wired
```mermaid
flowchart TD
  CMD["command.sh"] --> IN["install.sh"]
  IN --> RG["rgd_hook.jar"]
  IN --> LC["libcarplay_hook.so"]
  IN --> AR["altscreen_render"]
  IN --> MR["maneuver_render"]
  AR --> SH["shaders"]
  UN["uninstall.sh"] --> IN
```

## Trying it
```sh
ssh root@172.16.250.248 'mount -uw /mnt/app; mkdir -p /mnt/app/root/carplay'
scp -O -r mod/carplay/* root@172.16.250.248:/mnt/app/root/carplay/
ssh root@172.16.250.248 'sh /mnt/app/root/carplay/install.sh'
```

## Cost and gotchas
At your own risk; tested on a single AU37x firmware and confirmed on a Q2. A different train may black out the screen.
The cluster map requires a wired iPhone in most cases.

## What it is not
Not an Audi product.
Not compatible with another installed CarPlay mod.

## Alternatives
- luka-dev/mib2q-carplay-rgi: the project whose patches are ported here.

## For you
Skip it: a vehicle modification with opaque binaries, unrelated to your job.
