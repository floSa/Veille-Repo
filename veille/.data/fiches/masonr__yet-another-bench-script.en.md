# masonr/yet-another-bench-script

> **A shell script that measures disk, network and processor** on a Linux server without installation.

## The problem
Comparing rented servers requires installing and running several measurement tools, often with root rights.

## What it actually does
Runs fio (disk), iperf3 (network) and Geekbench (processor and memory).
Uses portable binaries if fio or iperf3 are missing, without privileges.
Outputs JSON, written to a file or sent to a URL.
Options disable each test.

## How it is wired
```mermaid
flowchart TD
  README["README.md"] --> Y["yabs.sh"]
  CR["bin/cross-compile.sh"] --> BIN["binaires fio et iperf3"]
  CO["bin/compile.sh"] --> BIN
  BIN --> Y
  Y --> GB["Geekbench"]
  Y --> JSON["sortie JSON"]
```

## Trying it
```bash
curl -sL yabs.sh | bash
wget -qO- yabs.sh | bash
curl -sL yabs.sh | bash -s -- -flags
```

## Cost and gotchas
Free (WTFPL). The network tests saturate the link and consume a lot of bandwidth (`-r` reduces, `-i` disables). `curl | bash` runs remote code and downloaded binaries: read the script first.

## What it is not
It is not a GPU benchmark nor a continuous monitoring tool.
Geekbench results are published on a web page.

## Alternatives
None named in the README.

## For you
Watch: handy for comparing VMs before deploying on them, useless for assessing a GPU.
