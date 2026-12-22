# akitaonrails/distrobox-gaming

> **Ansible playbooks** that set up an Arch distrobox for retro gaming with configured emulators.

## The problem
Reinstalling and tuning a dozen emulators by hand is long and not reproducible.

## What it actually does
Creates the container, installs packages, seeds configurations, links BIOS and ROMs, generates launchers, backs up and restores.
Many optional roles cover mods, textures and games under Wine.

## How it is wired
```mermaid
flowchart TD
  vars["group_vars et host_vars"] --> roles["roles"]
  pb["playbooks"] --> roles
  coll["collections/requirements.yml"] --> pb
  roles --> cfgd["config/docker"]
  scr["scripts"] --> data["steam-proton-compat.json"]
```

## Trying it
```bash
cd ansible
ansible-galaxy collection install -r collections/requirements.yml
cp host_vars/localhost.yml.example host_vars/localhost.yml
ansible-playbook site.yml
```

## Cost and gotchas
Free; paths and UID 1026 are set to the author's NAS, to be overridden. You supply ROMs, BIOS and games yourself.

## What it is not
Not a turnkey distribution or a source of games.
No declared licence.

## Alternatives
- None cited as a replacement in the README.

## For you
Watch: not for the gaming, but as a concrete example of a reproducible environment with Ansible and a container with an NVIDIA GPU.
