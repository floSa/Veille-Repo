# VirusTotal/vt-cli

> VirusTotal **command-line client**, for analysts and check automation.

## The problem
Checking files, URLs or domains one by one in the browser cannot be automated.

## What it actually does
Queries the records of files, URLs, domains and IPs, launches scans, searches and Retrohunts, manages LiveHunt YARA rules. YAML, JSON or CSV output, with field filtering via `--include` and `--exclude`.

## How it is wired
```mermaid
flowchart TD
  M["vt/main.go"] --> R["cmd/vt.go"]
  R --> F["cmd/file.go"]
  R --> S["cmd/search.go"]
  F --> C["utils/client.go"]
  S --> C
  C --> P["utils/printer.go"]
  P --> Y["yaml/yaml.go"]
  P --> CSV["csv/csv.go"]
```

## Trying it
```sh
git clone https://github.com/VirusTotal/vt-cli
cd vt-cli
make install
vt init
vt url http://www.virustotal.com --include=reputation,total_votes.*
```

## Cost and gotchas
The free key is limited in requests per minute; searches and downloads are paid. Submitted files go to VirusTotal: do not send sensitive data there. The key is stored in `~/.vt.toml`.

## What it is not
Not a local antivirus: everything goes through the service's API. The brew, winget and Chocolatey formulas are not maintained by VirusTotal.

## Alternatives
No alternative named in the README.

## For you
Worth watching: handy for checking downloaded artifacts in a pipeline, provided you accept sending to a third party and the quota.
