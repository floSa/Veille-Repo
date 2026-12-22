# freerouting/freerouting

> **Printed circuit board autorouter** for designers using KiCad and other software with the DSN format.

## The problem
Routing the traces of a circuit board by hand takes hours.

## What it actually does
Reads a `.dsn` file, routes the connections and exports a `.ses` session.
Works as a graphical interface, command line, API or MCP server.
Docker images and KiCad, Fusion and EasyEDA integrations.

## How it is wired
```mermaid
flowchart TD
  G["build.gradle"] --> M["src/main"]
  TS["src/test"] --> M
  KI["integrations/KiCad"] --> M
  MC["integrations/mcp-server"] --> M
  BE["scripts/benchmark"] --> M
```

## Trying it
```bash
java -jar path/to/freerouting.jar -de MyBoard.dsn -do MyBoard.ses -inc GND,VCC
npx -y @freerouting/freerouting-mcp-server
```

## Cost and gotchas
Java JRE 25 for the jar. The public API is in beta and requires a key. The maintainer limits himself to about 4 hours a week.

## What it is not
Not a complete CAD program.
Routing can take from a few minutes to several hours.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you have a hardware project: electronics falls outside the data field, despite the MCP server.
