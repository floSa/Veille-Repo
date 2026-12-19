# llnut/dnf

> Docker images of a private Dungeon & Fighter game server (modified Taiwanese versions), deployable through environment variables.

## The problem
Setting up a legacy game server by hand (gateway, MySQL database, channels) is slow and fragile.

## What it actually does
One container bundles the game server, database and login gateway, on Debian 13, Alma 9, Ubuntu 26 or CentOS 7. It handles several game versions, scheduled tasks (backups, cleanup), optional HTTPS and a migration procedure from CentOS 7 with `db-tool`. Clients are fetched through a Baidu link.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A[dnf-launcher.exe client] --> B[dnf-gate-server :5505]
  B --> C[Canaux df_game_r]
  C --> D[(MySQL 5.7)]
  E[s6-rc services] --> B
  E --> C
```

## Trying it
```bash
mkdir -p /data/log /data/mysql /data/data
docker run -d -e PUBLIC_IP=x.x.x.x -e DNF_DB_ROOT_PASSWORD=88888888 -e GATE_AES_KEY=<clé> llnut/dnf:debian13-qf1031-dc-latest
docker logs dnf
```
The full command in the README adds volumes, ports and `--shm-size=1g`.

## Cost and gotchas
Heavy memory use (the server may be killed for lack of RAM), swap recommended. Docker 29 requires a compatible seccomp profile. Multiple UDP and TCP ports to open. The example password must be changed.

## What it is not
A private server for a commercial game: the README asks that it be used for study only, not to open a public server. No license for the game or the supplied PVFs. Documentation in Chinese.

## Alternatives
- 1995chen/dnf: the original project this one derives from, with different variables and ports.

## For you
Ignore: a game server unrelated to data, AI or MLOps, with legal risk tied to the game.
