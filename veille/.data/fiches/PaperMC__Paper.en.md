# PaperMC/Paper

> High-performance **Minecraft server** with a plugin API, for administrators and Java developers.

## The problem
The original server has gameplay and mechanics inconsistencies.
Extending its behaviour requires a stable plugin API.

## What it actually does
You download the Paperclip jar and run it like an ordinary jar.
Plugins are discovered, loaded and enabled by the plugin manager, with their classloader.
The API publishes events, including profile lookup, and the server includes anti-xray.
It is distributed via Maven or Gradle to compile plugins.

## How it is wired
```mermaid
flowchart TD
  DEV["Développeur de plugin"] --> API["Server.java"]
  API --> PM["SimplePluginManager"]
  PM --> PS["ServerPluginProviderStorage"]
  PM --> JP["JavaPlugin"]
  JP --> CL["PluginClassLoader"]
  SRV["paper-server"] --> AX["antixray"]
```

## Trying it
```bash
./gradlew applyPatches
./gradlew createPaperclipJar
./gradlew tasks
```

## Cost and gotchas
Free. Compilation requires JDK 25 and an internet connection.
Versions 1.21.3 and earlier are in an archive repository.

## What it is not
Not a standalone game: it is a server for Minecraft.
The licence is not identified by GitHub, read it before any redistribution.

## Alternatives
No alternative named in the README.

## For you
Skip, since a game server has no use in data, AI or MLOps.
