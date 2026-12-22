# openmediavault/openmediavault

> **A Debian-based NAS system**, for home or small offices.

## The problem
Building a file server by hand requires configuring SMB, FTP, rsync and permissions one by one.

## What it actually does
Turns a Debian into a NAS with SSH, (S)FTP, SMB/CIFS, rsync and other services.
Extends through plugins, each a Debian package (FTP, antivirus, Podman, K8s).
Isolated environments (pbuilder, vagrant) are used to build the packages.

## How it is wired
```mermaid
flowchart TD
  inst["install.sh"] --> core["deb/openmediavault"]
  mk["deb/Makefile"] --> core
  mk --> ftp["deb/openmediavault-ftp"]
  mk --> pod["deb/openmediavault-podman"]
  mk --> k8s["deb/openmediavault-k8s"]
  pb["pbuilder/build.sh"] --> mk
```

## Trying it
```bash
wget -O - https://get.openmediavault.io | sh -
```

## Cost and gotchas
Free; the command runs as root on a Debian and the NAS takes exclusive control of the configuration.
No container or desktop graphical interface alongside.

## What it is not
It is not an application to add to an existing, already configured server.

## Alternatives
No alternative named in the README.

## For you
Watch if you want to host your datasets at home on a dedicated machine.
