# j-shelfwood/voxy-neoforge

> **Unofficial NeoForge port** of the Voxy mod, which extends Minecraft's view distance.

## The problem
The original version targets Fabric, and the compatibility layer adds overhead.

## What it actually does
Renders distant terrain at reduced detail, with transitions and fog.
Compiles block models for all render types.
Scripts validate the Mixin configuration and the signatures before the JAR.
Iris, Nvidium and Vivecraft are not ported.

## How it is wired
```mermaid
flowchart TD
  A["settings.gradle"] --> B["build.gradle"]
  C["gradle.properties"] --> B
  B --> D["src/main"]
  E["validate_mixin_config.py"] --> D
  F["test_signature_validation.sh"] --> D
```

## Trying it
```bash
git clone https://github.com/j-shelfwood/voxy-neoforge.git
cd voxy-neoforge
./gradlew build
```

## Cost and gotchas
Java required. Voxy is under "All Rights Reserved", so no JAR is distributed: you have to compile.
Sodium 0.6.13+ and Forgified Fabric API mandatory.

## What it is not
It is neither stable nor official: alpha status.

## Alternatives
- MCRcortex/voxy: the Fabric original.
- Sinytra/Connector: load the Fabric version without porting.

## For you
Skip, because it is a game mod with restrictive rights.
