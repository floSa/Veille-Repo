# zachlatta/sshtron

> **Multiplayer light-cycle game** playable in a terminal over SSH, for entertainment.

## The problem
Playing together without installing a client: a terminal with SSH is enough.

## What it actually does
You connect over SSH and join a game; you steer with WASD or vim keys.
Seven colors to choose from via the SSH username, assigned at random if the color is taken.
Project built in about 20 hours at a hackathon, as the author admits.

## How it is wired
```mermaid
flowchart TD
  MOD["go.mod"] --> MAIN["main.go serveur SSH"]
  MAIN --> GAME["game.go"]
  DF["Dockerfile"] --> MAIN
  SNAP["snapcraft.yaml"] --> MAIN
  SH["sshtron.sh"] --> MAIN
```

## Trying it
```bash
ssh sshtron.zachlatta.com
ssh-keygen -t rsa -f id_rsa
docker build -t sshtron .
docker run -t -d -p 2022:2022 --restart always --name sshtron sshtron
```

## Cost and gotchas
Free. The public server is not guaranteed; the README advises patching CVE-2016-0777 on your SSH client.
Do not use the keyboard arrows.

## What it is not
Not a maintained product: last push in 2023 and code quality announced as rough.
Not a work tool.

## Alternatives
None named in the README.

## For you
Skip it: fun as an example of an SSH server in Go, no use for data or AI.
