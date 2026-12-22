# digint/btrbk

> **Backup of btrfs subvolumes** through incremental snapshots, for Linux administrators.

## The problem
Backing up large volumes often by copying files is slow and inconsistent.

## What it actually does
Creates atomic snapshots and transfers them incrementally, locally or over SSH.
Retention policies, several targets, resumption after interruption.
Encrypted raw targets to non-btrfs storage, in experimental mode.

## How it is wired
```mermaid
flowchart TD
  A["btrbk.conf"] --> C["btrbk Perl"]
  F["btrbk.timer"] --> G["btrbk.service"]
  G --> C
  C --> E["ssh_filter_btrbk.sh"]
  C --> I["kdf_pbkdf2.py"]
```

## Trying it
```bash
wget https://raw.githubusercontent.com/digint/btrbk/master/btrbk
chmod +x btrbk
sudo ./btrbk ls /
btrbk -c /path/to/myconfig -v -n run
```

## Cost and gotchas
btrfs-progs 4.12 or later, Perl; root access required. Restrict the passwordless SSH key.

## What it is not
Does not restore: restoration is manual.
Local snapshots alone do not protect against a disk failure.

## Alternatives
No alternative named in the README.

## For you
To consider if your training machines run btrfs: it protects datasets and experiments at low cost; test a restore.
