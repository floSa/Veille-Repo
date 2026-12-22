# coolsnowwolf/lede

> Router firmware **sources**, derived from OpenWrt, with extra packages.

## The problem
Building router firmware with specific packages and chips requires a prepared source tree.

## What it actually does
The Makefile drives feeds, configuration, tools, toolchain, kernel and packages.
Adds packages in `package/lean` and support for Chinese architectures (loongarch64, Phytium).
Images come out in `bin/targets`.
The README describes Linux, WSL and macOS and contains hardware advertising.

## How it is wired
```mermaid
flowchart TD
  M["Makefile"] --> C["config"]
  F["feeds.conf.default"] --> P["package"]
  M --> T["tools"]
  T --> TC["toolchain"]
  TC --> TG["target/linux"]
  TG --> P
```

## Trying it
```bash
git clone https://github.com/coolsnowwolf/lede
cd lede
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make download -j8
make V=s -j1
```

## Cost and gotchas
Free. Long compilation with many dependencies; do not compile as root.
Default password `password` to change. Licence to check.

## What it is not
Not an image ready to flash.
Not the official OpenWrt repository; the documentation is mostly in Chinese.

## Alternatives
None named in the README.

## For you
Embedded networking with no link to data: skip unless you have a personal router project.
