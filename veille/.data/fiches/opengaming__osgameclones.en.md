# opengaming/osgameclones

> Database of free game clones and remakes, for players and contributors.

## The problem
Finding a free reimplementation of an old game requires digging through many sources.

## What it actually does
Games and their originals are described in YAML files validated by schemas.
A script generates the osgameclones.com site and a feed.
Additions go through a form or pull request.

## How it is wired
```mermaid
flowchart TD
  g["games/"] --> rnd["render.py"]
  o["originals/"] --> rnd
  sch["schema/games.yaml"] --> rnd
  tpl["templates/"] --> rnd
  rnd --> idx["index.html"]
  idx --> dk["Dockerfile"]
```

## Trying it
```bash
poetry install
make
make docker-build
make docker-run PORT=3000
```

## Cost and gotchas
Free; Poetry required, licence not identified by GitHub.

## What it is not
Not a collection of downloadable games.
The repository does not guarantee the state of each cited project.

## Alternatives
None named in the README.

## For you
Skip for your job; at best a small example of schema-validated YAML rendered to a static site.
