# kiddin9/Kwrt

> **Customised OpenWrt firmware for routers and boards, with à la carte extensions, in Chinese.**

## The problem
Compiling an OpenWrt with the right extensions for your board takes a long time.
Third-party plugins are scattered.

## What it actually does
Provides build configurations based on OpenWrt 25.12.
A common base applies patches and scripts, then each target adds its configuration and device trees.
Minimal firmware, customisable online, with an announced repository of more than 1000 third-party plugins.

## How it is wired
```mermaid
flowchart TD
  CC["devices/common/.config"] --> CD["devices/common/diy.sh"]
  CP["patches/feeds.patch"] --> CD
  CD --> MD["mediatek_filogic/diy.sh"]
  CD --> X8["x86_64/diy.sh"]
  CD --> RK["rockchip_armv8/diy.sh"]
  MD --> DTS["mediatek/dts"]
```

## Trying it
No command documented in the README: download or customise a firmware on openwrt.ai.

## Cost and gotchas
Flashing a router can render it unusable.
The plugins come from a third-party repository: trust rests on the maintainer.

## What it is not
Not the official OpenWrt project.
Settings designed for use in China, minimal documentation.

## Alternatives
- openwrt/openwrt: the official base, without third-party plugins.
- immortalwrt/immortalwrt: another derivative cited in the acknowledgements.

## For you
Skip: home network administration, and a poorly documented third-party firmware is a risk for your infrastructure.
