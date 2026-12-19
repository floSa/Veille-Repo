# typelevel/fs2

> Scala library of functional, effectful, polymorphic streams, for processing data streams.

## The problem
Processing data streams with effects and safe resource management, in a composable way, in Scala.

## What it actually does
`Stream` is built on `Pull`, `Chunk` and resource scope management. The io (files, sockets, TLS), scodec, reactive-streams and protocols modules plug into this core. Based on Cats and Cats-Effect, usable with other effect libraries such as Monix. Targets Scala 2.12, 2.13, 3, Scala.js and Scala Native.

## How it is wired
```mermaid
flowchart TD
  S["fs2/Stream.scala"] --> P["fs2/Pull.scala"]
  P --> C["fs2/Chunk.scala"]
  P --> O["internal/Scope.scala"]
  F["io/file/Files.scala"] --> S
  K["io/net/Socket.scala"] --> S
  K --> T["tls/TLSEngine.scala"]
  D["interop/scodec/StreamDecoder.scala"] --> S
```

## Trying it
No command documented in the README, which points to the fs2.io site and the official guide.

## Cost and gotchas
Free. Scala and Cats-Effect are essential: learning curve of pure functional programming. License present but not identified by GitHub.

## What it is not
Not a distributed compute engine like Spark: it is a stream library inside a single process.

## Alternatives
Monix is cited as another compatible effect library, not as a replacement.

## For you
Ignore: useful only if your data stack is in Scala with Cats-Effect; otherwise off topic.
