# GeeDook/mirava

> **List of package mirrors** hosted in Iran, with a check script.

## The problem
During outages or restrictions, international package repositories become unreachable from Iran.

## What it actually does
Lists local mirrors (Linux, PyPI, npm, Docker, Hugging Face) and a few global mirrors.
`check_mirrors.sh` tests their availability in parallel.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> CK["check_mirrors.sh"]
  CK --> YL["mirrors_list.yaml"]
  YL --> RD["README.md"]
  RD --> FA["README.fa.md"]
  CT["CONTRIBUTING.md"] -.-> YL
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/MiravaOrg/Mirava/refs/heads/main/check_mirrors.sh | bash
```

## Cost and gotchas
Free. The script ignores SSL errors (`--insecure`), and a third-party mirror may serve modified packages.

## What it is not
Not a guarantee of the reliability or integrity of the listed mirrors.

## Alternatives
- The TUNA, USTC or NJU mirrors cited in the README, outside Iran.

## For you
Skip: useful only if you work from Iran or for users there.
