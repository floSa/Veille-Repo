# alpinelinux/docker-alpine

> Official Alpine Linux Docker image, about 5 MB, for building lightweight containers.

## The problem
Common base images (ubuntu, debian) are heavy and lengthen builds and downloads.

## What it actually does
Provides a minimal image with the `apk` package manager and a well-stocked package repository. The README compares an ubuntu Dockerfile (169 MB, 28 s) to an alpine Dockerfile (41 MB, 4 s). The repository contains the Dockerfile and automation scripts, with Bats and Busted tests.

## How it is wired
```mermaid
flowchart TD
  FL["fetch-latest-releases.lua"] --> PB["prepare-branch.sh"]
  PB --> DF["Dockerfile"]
  DI[".dockerignore"] --> DF
  SPEC["tests/fetch-latest-releases_spec.lua"] -.-> FL
  BATS["tests/common.bats"] -.-> DF
  RD["README.adoc"] --> US["docs/usage.adoc"]
```

## Trying it
```bash
docker run alpine apk add --no-cache nodejs
```
```dockerfile
FROM alpine:3.16
RUN apk add --no-cache mysql-client
ENTRYPOINT ["mysql"]
```

## Cost and gotchas
Free, Docker required. The README's figures date from 2019 for command outputs. Alpine is not in the prerequisites list because it is the image itself.

## What it is not
Not a full system: it is a minimal base. The README does not address the compatibility of precompiled binaries with this image.

## Alternatives
progrium/busybox: a smaller BusyBox image but with a poor package index, according to the README. ubuntu and debian: heavier bases.

## For you
Adopt: a lightweight base for your ML service containers, provided you check that your compiled Python dependencies install on it.
