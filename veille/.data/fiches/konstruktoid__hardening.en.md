# konstruktoid/hardening

> Shell script for hardening an Ubuntu server, for system administrators.

## The problem
A freshly installed Ubuntu server has permissive settings that get fixed by hand, with no trace and no consistency.

## What it actually does
`ubuntu.sh` reads `ubuntu.cfg` then runs a series of functions: SSH, UFW firewall, auditd, sysctl, disabled kernel modules, PAM, passwords, AIDE, rkhunter, USBGuard, AppArmor. About 760 Bats tests check the settings, with Vagrant scripts, Lynis and OpenSCAP.

## How it is wired
```mermaid
flowchart TD
  CFG["ubuntu.cfg"] --> MAIN["ubuntu.sh"]
  MAIN --> SSH["scripts/sshdconfig"]
  MAIN --> AUD["scripts/auditd"]
  MAIN --> UFW["scripts/ufw"]
  MAIN --> SYS["scripts/sysctl"]
  AUD --> RULES["misc/audit-base.rules"]
  TEST["runTests.sh"] --> BATS["tests/sshd.bats"]
```

## Trying it
```bash
sudo apt-get -y install git net-tools procps --no-install-recommends
git clone https://github.com/konstruktoid/hardening.git
sudo bash ubuntu.sh
```

## Cost and gotchas
Free. The `CHANGEME` variable must be set in `ubuntu.cfg`, otherwise the script fails. Test it outside production first: it disables USB-storage, removes packages (including git) and turns off SSH password authentication.

## What it is not
Not idempotent and no longer actively maintained, according to the README. For a reproducible result, the author recommends the Ansible collection.

## Alternatives
konstruktoid/ansible-collection-hardening: an idempotent, maintained version.

## For you
Keep an eye on it: a good hardening checklist for your servers, but prefer the Ansible collection over this script.
