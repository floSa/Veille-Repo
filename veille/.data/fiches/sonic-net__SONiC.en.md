# sonic-net/SONiC

> **Documentation and governance repo** of the SONiC network system for data centre switches.

## The problem
Proprietary switch systems lock you into a single vendor.

## What it actually does
Hosts design documents, governance, the platform list, links to sources and a static site.
The described system runs on Linux, each function in a Docker container, with BGP and RDMA.
The system's code is not in this repo.

## How it is wired
Simplified diagram based on the code diagram.
```mermaid
flowchart TD
  R["README.md"] --> SC["sourcecode.md"]
  IDX["index.html"] --> MENU["menu.html"]
  TOC["sonic_docs_toc.md"] --> DOC["doc/"]
  JSON["sonic_image_links.json"] --> GEN["generate_sonic_image_links.sh"]
  GEN --> IMG["sonic_latest_images.html"]
  GOV["governance.md"] --> CTB["CONTRIBUTING.md"]
```

## Trying it
```bash
# Commandes à exécuter sur un commutateur SONiC
show interfaces status
show bgp summary
```

## Cost and gotchas
You need a compatible switch (ONIE install) or a virtual machine.
No licence declared for this repo.

## What it is not
Neither an installable image nor the source code.
Not a tool for a workstation.

## Alternatives
No alternative named in the README.

## For you
Skip, unless you are designing the RDMA network of a GPU cluster: the design documents then become useful.
