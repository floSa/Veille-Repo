# mkj/dropbear

> **Compact SSH server and client** for embedded systems and constrained environments.

## The problem
OpenSSH can be too heavy for a small device or a minimal image.

## What it actually does
Provides an SSH server and client, with key authentication and reading of `authorized_keys`.
Tools convert OpenSSH keys and generate server keys; an `scp` can be compiled.
It is possible to produce a single multi-purpose binary.

## How it is wired
```mermaid
flowchart TD
  conf["configure.ac et Makefile.in"] --> algo["src/algo.h"]
  agent["src/agentfwd.h"] --> algo
  algo --> ltc["libtomcrypt"]
  ltc --> ltm["libtommath"]
  fuzz["fuzz-harness.c"] --> algo
  tst["test/conftest.py"] --> algo
```

## Trying it
```bash
./dropbearkey -t ed25519 -f dropbear_ed25519_host_key
dropbearconvert openssh dropbear ~/.ssh/id_rsa ~/.ssh/id_rsa.db
dbclient -i ~/.ssh/id_rsa.db <hostname>
```

## Cost and gotchas
Free, license to be checked. Compilation described in INSTALL.md.
Run without root, the server handles neither pty nor other users; encrypted host keys are not supported.

## What it is not
Not a complete replacement for OpenSSH.
The documentation is deliberately brief.

## Alternatives
None named as a repository; the README only compares the key format with OpenSSH.

## For you
Worth knowing for giving SSH access to an embedded or edge device; on a classic server, keep OpenSSH.
