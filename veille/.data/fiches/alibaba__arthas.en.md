# alibaba/arthas

> **Live diagnostics** for Java applications in production, with no restart or code change.

## The problem
In production, you can neither attach a debugger nor redeploy just to add logs.

## What it actually does
Attaches to a running JVM and observes method parameters, returns and exceptions.
Traces slow calls, decompiles, reloads classes and generates flame graphs.
Access by command line, web console or the MCP server present in the repository.

## How it is wired
```mermaid
flowchart TD
  B["Bootstrap.java"] --> A["ArthasAgent.java"]
  A --> J["JVM cible"]
  T["TelnetConsole.java"] --> C["CommandExecutorImpl.java"]
  M["McpServer.java"] --> C
  C --> I["TransformerManager.java"]
  I --> R["résultats"]
```

## Trying it
```bash
curl -O https://arthas.aliyun.com/arthas-boot.jar
java -jar arthas-boot.jar
```

## Cost and gotchas
Java 8 or later required. The remote console and class reloading give strong power over the process: restrict access.

## What it is not
Not a continuous monitoring solution, and nothing for Python. Instrumentation has a cost on the observed methods.

## Alternatives
None named in the README apart from derivatives (Bistoury).

## For you
Watch: valuable only if you run JVM services, for example around Spark or Kafka.
