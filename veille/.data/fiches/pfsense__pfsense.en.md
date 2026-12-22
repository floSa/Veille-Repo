# pfsense/pfsense

> FreeBSD-based **firewall distribution**, administered through a web interface, for business or home networks.

## The problem
Commercial firewalls are expensive and limit features; configuring rules by hand on Unix is hard.

## What it actually does
Custom kernel and third-party packages, with a web interface to configure all components without editing rules. The code contains the PHP interface, configuration files and image build scripts.

## How it is wired
```mermaid
flowchart TD
  build["build.sh"] --> common["tools/builder_common.sh"]
  build --> defs["tools/builder_defaults.sh"]
  common --> etc["src/etc"]
  common --> usr["src/usr"]
  common --> tpl["tools/templates"]
  test["tests/ConfigLibTest.php"] --> usr
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free software; Netgate sells preinstalled hardware and support. There is a learning curve for anyone unfamiliar with professional firewalls.

## What it is not
Not a package to install on an existing Linux: it is a complete system. The repository mainly serves to build and contribute.

## Alternatives
None named as a substitute in the README, which cites m0n0wall (abandoned) as an ancestor.

## For you
Skip on the data and AI side; only worth noting if you set up a homelab and want to isolate your compute servers.
