# HamedAp/ShahanPanel

> **Web panel** for managing SSH accounts and their traffic on an Ubuntu server.

## The problem
Creating, limiting and expiring SSH or tunnel accounts by hand is laborious.
Per-user consumption tracking is missing.

## What it actually does
It adds, renews and deletes users with a traffic quota, duration and number of devices.
It shows server status, backs up the database, sends Telegram messages and exposes a token API.
It also configures protocols such as TUIC or OpenVPN, some reserved for the Pro version.

## How it is wired
```mermaid
flowchart TD
  INS["install.sh"] --> UI["user/index.php"]
  LOG["user/login.php"] --> UI
  UI --> ADD["New-Server/adduser"]
  UI --> DEL["New-Server/delete"]
  UI --> ONL["New-Server/online.php"]
  ONL --> SYNC["New-Server/syncdb.php"]
  INS --> XR["xray-install.sh"]
```

## Trying it
```bash
bash <(curl -Ls https://raw.githubusercontent.com/HamedAp/Ssh-User-management/master/install.sh --ipv4)
```

## Cost and gotchas
Limited free version, paid Pro version. The remote script runs directly on the server: read it first, and the interface displays users' passwords.

## What it is not
Not a general system administration tool. It is mainly aimed at reselling tunnel access.
The protocol table shows incomplete functions.

## Alternatives
None cited in the README.

## For you
Skip, since it is for managing tunnel access and installs everything through a remote script, of no interest for MLOps work.
