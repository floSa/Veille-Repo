# qichiyuhub/rule

> **Configurations** and routing rules for proxy clients, published as a video demonstration.

## The problem
Writing a proxy client configuration from scratch takes a long time.

## What it actually does
Offers sing-box, Mihomo and DAE profiles, routing lists, and scripts for training a model for Mihomo.

## How it is wired
Simplified diagram based on the one provided.
```mermaid
flowchart TD
  U["utilisateur"] --> SB["profils sing-box"]
  U --> MH["profils Mihomo"]
  U --> RU["proxy.list et direct.list"]
  T["train_flexible.py"] --> P["go_parser.py"]
  T --> M["modèle entraîné"]
```

## Trying it
No command documented.

## Cost and gotchas
License not declared and re-sharing forbidden in mainland China. The author invites you to fork and adapt.

## What it is not
Neither software nor universal rules; no proxy server provided.

## Alternatives
not documented

## For you
Skip: personal configurations without a license, with no value for data work.
