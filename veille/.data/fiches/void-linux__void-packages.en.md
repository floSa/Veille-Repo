# void-linux/void-packages

> Recipes and build script for the packages of the Void Linux distribution.

## The problem
Building packages by hand dirties the host system and reproduces poorly.
You need recipes and an isolated environment.

## What it actually does
The `xbps-src` script downloads sources, compiles them in a chroot and produces XBPS packages.
Each package has its `template` under `srcpkgs/`; shared build styles and hooks avoid repetition.
Handles cross-compilation, musl, distcc and signing of local repositories.

## How it is wired
```mermaid
flowchart TD
  CONF["etc/defaults.conf"] --> XS["xbps-src"]
  XS --> PKG["srcpkgs"]
  PKG --> BS["common/build-style"]
  XS --> HK["common/hooks"]
  XS --> CP["common/cross-profiles"]
```

## Trying it
```bash
git clone https://github.com/void-linux/void-packages.git
cd void-packages
./xbps-src binary-bootstrap
./xbps-src pkg <package_name>
```

## Cost and gotchas
Free. You need xbps and Linux namespaces; building as root is refused.
The `ethereal` chroot method destroys the host system: reserved for disposable containers.

## What it is not
Not the distribution itself or a binary repository.
Usable on another distribution, but the packages target Void.

## Alternatives
No alternative repository named in the README.

## For you
Skip unless you use Void Linux: system packaging, far from common MLOps needs.
