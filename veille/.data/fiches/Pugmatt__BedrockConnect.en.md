# Pugmatt/BedrockConnect

> **Minecraft Bedrock server list** for console players without a native list.

## The problem
Consoles do not let you add third-party servers in the game.

## What it actually does
Displays a server list in the game, then transfers the player to the chosen server.
A custom DNS redirects the featured servers' domains to the instance.
Self-hosted with Java or Docker.

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml"] --> SRC["serverlist-server/src"]
  SRC --> DF["Dockerfile"]
  DF --> BC["docker/bedrockconnect"]
  DC["docker-compose.yml"] --> BC
  DC --> B9["docker/bind9 DNS"]
```

## Trying it
```bash
java -jar BedrockConnect-1.0-SNAPSHOT.jar
docker run -p 19132:19132/udp -p 19132:19132/tcp pugmatt/bedrock-connect
```

## Cost and gotchas
Java 17 required. The DNS method entrusts the console's name resolution to a third party; the public "Add Friend" bots are disabled.

## What it is not
Not a game server: it only redirects.
Public instances do not share their player base.

## Alternatives
MCXboxBroadcast: a complementary connection method through the Friends menu.

## For you
Skip: console leisure, unrelated to data.
