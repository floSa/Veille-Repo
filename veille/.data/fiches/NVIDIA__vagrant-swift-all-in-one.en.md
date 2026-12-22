# NVIDIA/vagrant-swift-all-in-one

> **Vagrant tooling** that builds a complete OpenStack Swift VM, for its developers.

## The problem
Installing a full Swift by hand to develop and test is long and hard to reproduce.

## What it actually does
The Vagrantfile runs Cinc recipes that install the code, build the rings and generate the configurations. Scripts (`rebuildswift`, `resetswift`, `vtox`) reapply, clean or test. A statsd-to-Prometheus exporter is optional.

## How it is wired
```mermaid
flowchart TD
  LOC["localrc-template"] --> VF["Vagrantfile"]
  VF --> DEF["recipes/default.rb"]
  DEF --> SRC["source.rb"]
  DEF --> RINGS["rings.rb"]
  DEF --> CONF["configs.rb"]
  RB["bin/rebuildswift"] --> RINGS
```

## Trying it
```bash
cp localrc-template localrc
source localrc
vagrant up
vagrant ssh
rebuildswift
```

## Cost and gotchas
Free, but you need Vagrant and a virtualisation provider (VirtualBox, libvirt, VMware or Parallels) depending on the OS and architecture.

## What it is not
It is not a production deployment: it is a development environment on a single machine.

## Alternatives
No alternative named in the README.

## For you
Skip unless you develop on Swift: for an object storage need in a data project, this contribution environment is off topic.
