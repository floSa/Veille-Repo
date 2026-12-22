# 521xueweihan/GitHub520

> An automatically updated hosts **file** to improve access to GitHub from certain networks.

## The problem
On some networks, GitHub is slow and its images do not display.

## What it actually does
Python scripts resolve the IPs of GitHub domains and publish `hosts` and `hosts.json`.
You copy the content into the hosts file, or subscribe through SwitchHosts or AdGuard.

## How it is wired
```mermaid
flowchart TD
  C["common.py"] --> F["fetch_ips.py"]
  F --> U["update_ips.py"]
  U --> H["hosts"]
  U --> J["hosts.json"]
  T["README_template.md"] --> R["README.md"]
```

## Trying it
```bash
sudo sh -c 'sed -i "/# GitHub520 Host Start/Q" /etc/hosts && curl https://raw.hellogithub.com/hosts >> /etc/hosts'
```

## Cost and gotchas
Modifies `/etc/hosts` with root rights from a third-party server: risk of redirection.
The README announces a server expiry on 31/12/2026.

## What it is not
Not a VPN or a proxy; the project says it is still in testing.
No declared licence.

## Alternatives
- SwitchHosts: the recommended tool to manage the file.

## For you
Entrusting your `/etc/hosts` to a third party is not justified without a real blocking of GitHub.
