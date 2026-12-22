# DaoCloud/public-image-mirror

> **Container image mirror** to speed up downloads from China.

## The problem
Registries such as `gcr.io` are slow to reach from China.

## What it actually does
You prefix the image name with `m.daocloud.io/` to go through the mirror.
The sha256 digests remain those of the source; the cache lasts 30 days.
An allow list governs which images are admitted; the server code is elsewhere.

## How it is wired
```mermaid
flowchart TD
  USER["Utilisateur"] --> MIR["Service miroir"]
  MIR --> UP["Registre amont"]
  MIR --> CACHE["Cache d'images"]
  WF["update-allows-list.yml"] --> AL["allows.txt"]
  SK["SKILL.md"] --> AL
  USER --> LOC["docs/local-cache"]
```

## Trying it
```bash
docker run -d -P m.daocloud.io/docker.io/library/nginx
```

## Cost and gotchas
Allow list and rate limiting, saturation at peak hours in China.
Tags such as `latest` may serve an old version.

## What it is not
Not a registry to push your images to.
Presumably of no use outside China.

## Alternatives
- wzshiming/repimage: a Kubernetes webhook that rewrites images, as a complement rather than a replacement.

## For you
Skip: outside China, it adds an intermediary with no benefit to your deployment pipelines.
