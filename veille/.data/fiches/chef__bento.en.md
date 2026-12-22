# chef/bento

> **Packer templates** to build Vagrant boxes, for infrastructure and testing teams.

## The problem
Building reproducible virtual machine images for several systems and hypervisors is laborious.

## What it actually does
Provides Packer templates and a Ruby `bento` CLI.
`build`, `list`, `test` (test-kitchen) and `upload` to Vagrant Cloud commands.
Targets VirtualBox, VMware, Parallels, UTM, qemu and Hyper-V; the last two are experimental.
Some of the boxes are published under the bento organization.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/bento"] --> CLI["lib/bento/cli.rb"]
  CLI --> RUN["lib/bento/runner.rb"]
  RUN --> PE["lib/bento/packerexec.rb"]
  PE --> VARS["os_pkrvars"]
  PE --> BLD["pkr-builder.pkr.hcl"]
  BLD --> SCR["packer_templates/scripts"]
```

## Trying it
```bash
vagrant box add bento/ubuntu-18.04
bento build os_pkrvars/debian/debian-13-x86_64.pkrvars.hcl
bento list
bento test
```

## Cost and gotchas
Requires Packer 1.7+, Vagrant 2.4+, a hypervisor and Ruby for the CLI.
Proprietary systems (RHEL, SUSE) require you to supply the ISOs yourself.

## What it is not
Not a container or cloud image tool.
Not all boxes from the experimental providers exist on Vagrant Cloud.

## Alternatives
No alternative named in the README.

## For you
Skip: MLOps relies mostly on containers; useful only if you have to test on real virtual machines.
