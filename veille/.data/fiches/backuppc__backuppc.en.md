# backuppc/backuppc

> **Disk-based backup server** for Linux, Windows and macOS fleets, for administrators.

## The problem
Backing up many workstations duplicates the same files and often requires an agent on every machine.

## What it actually does
It retrieves data via SMB, rsync or tar over ssh, with no client software.
Files identical across workstations are stored only once, with compression.
A CGI interface lets you monitor, launch and restore, and reminders are sent by email.

## How it is wired
```mermaid
flowchart TD
  C["conf/config.pl"] --> D["bin/BackupPC"]
  D --> DU["bin/BackupPC_dump"]
  D --> N["bin/BackupPC_nightly"]
  DU --> X["Xfer Rsync, Smb, Tar"]
  DU --> ST["Storage/Text.pm"]
  W["cgi-bin/BackupPC_Admin"] --> B["CGI/Browse.pm"]
  B --> L["Lib.pm"]
```

## Trying it
```bash
tar zxf BackupPC-__VERSION__.tar.gz
cd BackupPC-__VERSION__
perl configure.pl
```

## Cost and gotchas
Free, installation as root. Actual needs: Perl, BackupPC::XS, rsync-bpc and Samba for Windows. Version 4 is not packaged for every distribution.

## What it is not
Not an off-site archive on its own: permanent copies on tape have to be planned separately. The list of tested systems is old.

## Alternatives
No alternative repository named in the README.

## For you
Worth considering to back up a few servers or workstations in a lab; not a data or model versioning tool.
